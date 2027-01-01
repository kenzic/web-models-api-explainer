# References and API notes

This document defines the complete API, examples, implementation notes, and public background reading. The API examples below describe this [proposal](README.md).

## API at a glance

This is an overview of the proposed API and not a complete Web IDL specification. See the [explainer](README.md) for the proposal's goals, consent rules, and design discussion.

```js
// Ask for access to one model.
navigator.models.requestAccess(model); // Promise<{ model, status }>

// Use a model after access is granted.
navigator.models.generate(model, input); // Promise<GenerateResult>
navigator.models.stream(model, input);   // ModelStream
navigator.models.embed(model, input);    // Promise<EmbedResult>

// Bind a model for repeated calls.
navigator.models.session(model); // Promise<ModelSession>

// Read only the models the caller has been granted.
navigator.models.info(model); // Promise<ModelInfo>
navigator.models.list();      // Promise<ModelInfo[]>
```

The root inference and session calls can also start the consent flow when made with the required user action. They cannot bypass it.

### Inputs and results

| Type | Shape and meaning |
| --- | --- |
| Generation input | A string, or an options object with a `messages` array. Each message has a `role` and content. |
| `GenerateResult` | `data`, `message`, `model`, `toolCalls`, `finishReason`, `usage`, and optional `reasoning`. `data` can be absent when the requested answer did not finish. |
| `ModelStream` | An async iterable of chunks plus a `completed` promise for the assembled `GenerateResult`. Text chunks use `delta.text`. |
| Embedding input | A string, a list of strings, or an object with an `input` member holding either. |
| `EmbedResult` | `vectors`, `model`, and `usage`. Keep the model ID with stored vectors. |
| `ModelInfo` | `model`, `displayName`, `availability`, `capabilities`, `contextWindow`, `maxOutputTokens`, and `defaultOptions`. Details require a grant. |
| Access result | `model` and `status`, where status is `"granted"` or `"denied"`. A failed request can also reject. |

### Sessions

A session has the same inference methods with its model already bound:

```js
const session = await navigator.models.session(model); // Promise<ModelSession>
session.generate(input); // Promise<GenerateResult>
session.stream(input);   // ModelStream
session.embed(input);    // Promise<EmbedResult>

session.measureInputUsage(input); // Promise<number>, text chat only in alpha
session.destroy();               // Release the session.
```

It also exposes `model`, `capabilities`, `inputUsage`, and `inputQuota`. A session keeps no hidden conversation history. The app passes prior messages on each call and can reuse the returned assistant `message` for that purpose.

### Permission state

```js
const permission = await navigator.permissions.query({
  name: "models",
  model: "<model-id>"
});
```

This query does not prompt or disclose whether an ungranted model exists. 

> Note: Public model ID assignment and cross-browser compatibility rules remain open questions.

### Reading a result

A generation result includes `data`, the assistant `message`, the `model` ID, usage counts, and any `toolCalls`. `finishReason` tells the app what happened:

| `finishReason` | Meaning | How to use the result |
| --- | --- | --- |
| `stop` | The model finished its answer. | Read `data` as text, or as a checked object if a schema was requested. |
| `length` | The answer reached its limit. | Text may be partial. With a schema, `data` is absent. |
| `toolCall` | The model proposed tool calls. | Check the calls, run allowed actions, and send the results back. |

Keep `message` to continue the conversation. A turn can contain both text and tool calls. Failed requests reject their promises.

### Capabilities

| Capability | What it enables |
| --- | --- |
| `generate` | Text generation and streaming. |
| `generate.output.schema` | Answers that match a JSON Schema. |
| `generate.tools` | Calls for the app to handle. |
| `generate.reasoning` | A request for extra model reasoning work. |
| `generate.input.image` | Image input to generation. |
| `generate.input.audio` | Audio input to generation. |
| `embed` | Text vectors through `embed()`. |

Model info includes its ID, availability, coarse context and output limits, and default options. The limits are coarsened to reduce fingerprinting.

### Streaming and stopping work

`stream()` returns an async iterable. Its `completed` promise returns the full result in the same form as `generate()`.

```js
const controller = new AbortController();
const stop = () => controller.abort();
stopButton.addEventListener("click", stop);

try {
  const stream = navigator.models.stream(model, {
    messages: [{ role: "user", content: "Explain the water cycle." }],
    signal: controller.signal
  });

  // Observe completion at once, since either path can report an error.
  const completion = stream.completed;
  completion.catch(() => {});

  for await (const chunk of stream) {
    if (chunk.delta?.text) output.append(chunk.delta.text);
  }

  const result = await completion;
  showFinishReason(result.finishReason);
} catch (error) {
  showMessage(error.name === "AbortError" ? "Stopped." : "Generation failed.");
} finally {
  controller.abort();
  stopButton.removeEventListener("click", stop);
}
```

Use the signal to stop generation.

### Getting a structured answer

A model with `generate.output.schema` can return an object that matches a schema:

```js
const result = await navigator.models.generate(model, {
  messages: [{ role: "user", content: "Give this note a short title: " + note }],
  output: {
    schema: {
      type: "object",
      properties: { title: { type: "string" } },
      required: ["title"],
      additionalProperties: false
    }
  }
});

if (result.finishReason === "stop") {
  titleInput.value = result.data.title;
}
```

With a schema, a successful `stop` result has valid `data`. If the answer hits its length limit, `data` is absent. Unsupported schemas are rejected.

### Session example and usage

A session binds one model and can keep it loaded between calls. It offers `generate()`, `stream()`, and `embed()` with the model ID already supplied. The model's capabilities determine which calls work.

```js
const session = await navigator.models.session(model);

try {
  const messages = [{ role: "user", content: "What is a service worker?" }];
  const first = await session.generate({ messages });

  messages.push(first.message);
  messages.push({ role: "user", content: "Give me an example." });
  const second = await session.generate({ messages });
  output.textContent = second.data ?? "";
} finally {
  session.destroy();
}
```

The app passes the conversation on each call; sessions do not save earlier turns. Reuse the returned `message`, which may include tool calls or reasoning needed for the next turn.

For text chat, `session.measureInputUsage(input)` measures input without generating an answer. `inputUsage` reports input use for the latest completed turn, and `inputQuota` gives a coarse capacity limit. Usage does not accumulate across turns.

### Tools, reasoning, and media

**Tools.** A request can include `tools`, each with a name, description, and JSON Schema for its arguments. The model returns calls in `result.toolCalls`. The app appends `result.message`, checks and runs allowed calls, and adds a `tool` message for each result. Each uses `toolCallId` to identify the call it answers. The app then sends the updated messages back. The browser never runs tools or page callbacks itself.

The proposal allows text and tool calls in the same turn. Tool stream chunks carry complete, checked calls after the turn's text.

**Reasoning.** Set `reasoning: { effort: "low" }` to request extra model work. Other levels are `medium`, `high`, and `max`. Effort controls a work budget; answer quality and elapsed time can vary. The result may include a separate reasoning trace.

**Media.** A user message can contain typed parts:

```js
const result = await navigator.models.generate(model, {
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "Describe this photo." },
      { type: "image", image: photoFile }
    ]
  }]
});
```

`photoFile` is a `File` or `Blob` the app already has, such as a file the user selected. Audio uses `{ type: "audio", audio: audioFile }`. Image and audio inputs require models with the `generate.input.image` and `generate.input.audio` capabilities, respectively. Each call accepts one media part: an image or an audio clip.

### Errors

| Error | Common cause |
| --- | --- |
| `NotAllowedError` | Access was denied or revoked. |
| `SecurityError` | Permissions Policy blocks use. |
| `QuotaExceededError` | The request exceeds a resource limit. |
| `NotSupportedError` | The requested input or option is unsupported. |
| `InvalidStateError` | The model lacks a needed capability, or the session is no longer usable. |

Errors before a grant must not reveal whether a model exists.

## Public references

| Reference | Relevance |
| --- | --- |
| [Prompt API](https://github.com/webmachinelearning/prompt-api) | Browser-managed language models, prompting, tools, structured output, and media. The explainer discusses whether named models should extend this API. |
| [Mozilla's Prompt API position](https://github.com/mozilla/standards-positions/issues/1213) | Concerns about model-dependent behavior, updates, neutrality, and evidence for standardization. This is a position on the Prompt API, not Web Models. |
| [WebGPU](https://www.w3.org/TR/webgpu/) | A way for sites to run their own model workloads on the GPU. |
| [WebAssembly](https://webassembly.org/) | A way for sites to ship code that runs models. |
| [Permissions API](https://www.w3.org/TR/permissions/) | The permission-query and change-notification pattern used by the proposal. |
| [Permissions Policy](https://www.w3.org/TR/permissions-policy/) | The mechanism for controlling API access in embedded frames. |

These references explain related web features. They do not imply that those projects endorse Web Models or have adopted its proposed extensions.

# Disclosure

> Code examples and API spec descriptions in this doc were generated by AI using an internal spec maintained by humans.