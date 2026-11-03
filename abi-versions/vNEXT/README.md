# Proxy-Wasm ABI vNEXT specification

---

Status: **WORK-IN-PROGRESS**

---

# Terminology

- *Plugin* - a WebAssembly module implementing Proxy-Wasm ABI. There are
  3 types of plugins: *HTTP*, *Stream* (TCP) and *Background task*.

- *Host* - a proxy or another environment that executes Proxy-Wasm Plugin
  inside the WebAssembly Virtual Machine (WasmVM).

- *Hostcall* - a function call from Plugin to Host.

- *Callback* - a function call from Host to Plugin (usually, as a result
  of an external event).

- *Plugin Context* (also known as *Root Context*) - a context in which
  operations not related to any specific request or stream are executed.

- *Stream Context* - a context in which operations from a specific HTTP
  request/response pair or TCP stream are executed.


# Callbacks and Functions

### Callbacks exposed by the Wasm module

All callbacks (entry points named `proxy_on_<event>`) are optional,
and are going to be called only if exposed by the Wasm module, and
not restricted by the host due to policy and/or other reasons.

All callbacks, other than the [integration] and [memory management]
functions, include a unique context identifier as the first parameter,
which can be used to distinguish between different contexts.


### Functions exposed by the host

All functions exposed by the host are optional, unless specified otherwise,
and their availability is gated on advertised [host features].

All Proxy-Wasm functions exposed by the host return [`proxy_status_t`],
which indicates status of the call (success, invalid memory access,
etc.). Return values are written into memory pointed by `return_<value>`
parameters.

Hosts are expected to return `NOT_SUPPORTED` status for functions which are
unimplemented or unavailable due to configuration or policy.


## Integration

### Callbacks exposed by the Wasm module

#### `proxy_abi_version_0_x_x`

* params:
  - none
* returns:
  - none

Function marker used during linking to advertise Wasm module's support
for Proxy-Wasm ABI vNEXT.

This function is never called.


#### `_initialize`

* params:
  - none
* returns:
  - none

Called when the Wasm module is first loaded.

This function is always supported.


#### `main`

* params:
  - `i32 (uint32_t) unused`
  - `i32 (uint32_t) unused`
* returns:
  - `i32 (uint32_t) unused`

> **Warning**
> This is called only if [`_initialize`] is also exported.

Called when the Wasm module is first loaded, after [`_initialize`].

This function is always supported.


#### `_start`

* params:
  - none
* returns:
  - none

> **Warning**
> This is called only if [`_initialize`] is not exported.

Called when the Wasm module is first loaded.

This function is always supported.


### Functions exposed by the host

#### `proxy_get_host_features`

* params:
  - `i32 (uint8_t **) return_serialized_features_data`
  - `i32 (size_t *) return_serialized_features_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves a list of key-value pairs containing supported [host features].

Returned list (`return_serialized_features_data`,
`return_serialized_features_size`) is [serialized].

Returned `status` value is:
- `OK` on success.
- `INVALID_MEMORY_ACCESS` when `return_serialized_features_data` and/or
  `return_serialized_features_size` point to invalid memory address.

This function is always supported.


## Memory management

### Callbacks exposed by the Wasm module

#### `proxy_on_memory_allocate`

* params:
  - `i32 (size_t) memory_size`
* returns:
  - `i32 (uint8_t *) memory_data`

Called to allocate continuous memory buffer of `memory_size` using
the in-VM memory allocator.

Plugin must return `memory_data` pointing to the start of the allocated
memory.

Returning `0` indicates failure.

This function is always supported.


## Plugin lifecycle

### Callbacks exposed by the Wasm module

#### `proxy_on_plugin_create`

* params:
  - `i32 (uint32_t) plugin_context_id`
  - `i32 (size_t) plugin_configuration_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Called when the host starts the Proxy-Wasm plugin.

Its configuration (of `plugin_configuration_size`) can be retrieved
using [`proxy_get_buffer_bytes`] with `buffer_id` set to
`PLUGIN_CONFIGURATION`.

Returned `status` value is:
- `OK` on success.
- `FAILED` when configuration processing and plugin instantiation failed.
- `DUPLICATE_ID` for duplicate `plugin_context_id`.
- `REFUSED` to indicate that plugin cannot be instantiated at this time
  (e.g. due to Wasm VM being at capacity).
- `GOAWAY` to indicate that no new plugins will be instantiated in this
  Wasm VM.

This function is gated on [`HAS_CORE`] host feature.


#### `proxy_on_plugin_shutdown`

* params:
  - `i32 (uint32_t) plugin_context_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Called when the host stops the Proxy-Wasm plugin (`plugin_context_id`).

Returned `status` value is:
- `OK` to allow the host to finalize and delete context.
- `PENDING` to indicate that the context is still being used,
  and that plugin is going to call [`proxy_plugin_done`] later
  to allow the host to finalize and delete that context.

This function is gated on [`HAS_CORE`] host feature.


### Functions exposed by the host

#### `proxy_plugin_done`

* params:
  - `i32 (uint32_t) plugin_context_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Indicates to the host that the plugin is done processing context
(`plugin_context_id`).

This should be used after returning `false` in [`proxy_on_plugin_shutdown`].

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `plugin_context_id`.
- `BAD_ARGUMENT` when `plugin_context_id` was not pending finalization.

This function is gated on [`HAS_CORE`] host feature.


## Stream Context lifecycle

### Callbacks exposed by the Wasm module

#### `proxy_on_context_create`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (`[`proxy_context_type_t`]`) context_type`
  - `i32 (uint32_t) plugin_context_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Called when the host creates a new stream context (`context_id`)
of type `context_type` for plugin (`plugin_context_id`).

Returned `status` value is:
- `OK` on success.
- `DUPLICATE_ID` for duplicate `context_id`.
- `BAD_ARGUMENT` for unknown `context_type`.
- `UNKNOWN_RESOURCE_ID` for unknown `plugin_context_id`.
- `REFUSED` to indicate that stream context cannot be instantiated
  at this time (e.g. due to Wasm VM being at capacity).
- `GOAWAY` to indicate that no new contexts will be instantiated
  in this Wasm VM.

This function is gated on [`HAS_CORE`] host feature.


#### `proxy_on_context_finalize`

* params:
  - `i32 (uint32_t) context_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Called after the host is done processing stream context (`context_id`),
but before releasing its state.

This can be used e.g. for generating final log entries.

After completing this callback, plugin should stop tracking this context
and remove all associated state.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.

This function is gated on [`HAS_CORE`] host feature.


## Logging

### Functions exposed by the host

#### `proxy_log`

* params:
  - `i32 (`[`proxy_log_level_t`]`) log_level`
  - `i32 (const char *) message_data`
  - `i32 (size_t) message_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Logs message (`message_data`, `message_size`) at the `log_level`.

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for unknown `log_level`.
- `INVALID_MEMORY_ACCESS` when `message_data` and/or `message_size`
  point to invalid memory address.

This function is gated on [`HAS_LOGGING`] host feature.


#### `wasi_snapshot_preview1.fd_write`

* params:
  - `i32 (`[`wasi_fd_id_t`]`) fd_id`
  - `i32 (wasi_iovec_array_t) iovec`
  - `i32 (size_t) iovec_size`
  - `i32 (size_t *) return_written_bytes`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Logs message (`iovec`, `iovec_size`).

When `fd_id` is `STDOUT`, then it's logged at the `INFO` level.

When `fd_id` is `STDERR`, then it's logged at the `ERROR` level.

Returned `errno` value is:
- `SUCCESS` on success.
- `BADF` for unknown or unsupported `fd_id`.
- `FAULT` when `iovec`, `iovec_size` and/or `return_written_bytes`
  point to invalid memory address.

This function is gated on [`HAS_WASI_PREVIEW1_CORE`] host feature.


#### `proxy_get_log_level`

* params:
  - `i32 (`[`proxy_log_level_t`]` *) return_log_level`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves host's current log level (`return_log_level`).

This can be used to avoid creating log entries that are going to be
discarded by the host.

> **Note**
> Hosts might change the log level at runtime, and currently there is
> no callback to notify the Wasm module about it, so `return_log_level`
> can become stale.

Returned `status` value is:
- `OK` on success.
- `INVALID_MEMORY_ACCESS` when `return_log_level` points to invalid
  memory address.

This function is gated on [`HAS_LOGGING`] host feature.


## Clocks

### Functions exposed by the host

#### `proxy_get_current_time_nanoseconds`

* params:
  - `i32 (uint64_t *) return_time`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

> **Warning**
> This function has been deprecated in favor of
> [`wasi_snapshot_preview1.clock_time_get`].

Retrieves current time (`return_time`), or the approximation of it.

> **Note**
> Hosts might return approximate time (e.g. frozen at the context
> creation) to improve performance and/or prevent various attacks,
> so consumers shouldn't assume that time changes during callbacks.

Returned `status` value is:
- `OK` on success.
- `INVALID_MEMORY_ACCESS` when `return_time` points to invalid memory
  address.

This function is gated on [`HAS_CORE`] host feature.


#### `wasi_snapshot_preview1.clock_time_get`

* params:
  - `i32 (`[`wasi_clock_id_t`]`) clock_id`
  - `i64 (uint64_t) unused`
  - `i32 (uint64_t *) return_time`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Retrieves current time (`return_time`), or the approximation of it.

> **Note**
> Hosts might return approximate time (e.g. frozen at the context
> creation) to improve performance and/or prevent various attacks,
> so consumers shouldn't assume that time changes during callbacks.

Returned `errno` value is:
- `SUCCESS` on success.
- `NOTSUP` for unknown or unsupported `clock_id`.
- `FAULT` when `return_time` points to invalid memory address.

This function is gated on [`HAS_WASI_PREVIEW1_CORE`] host feature.


## Timers

> **Note**
> The default timer can be accessed using `timer_id=0`.


### Functions exposed by the host

#### `proxy_create_timer`

* params:
  - `i32 (uint32_t) tick_period`
  - `i32 (bool) one_time`
  - `i32 (uint32_t*) return_timer_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Creates a new timer.

When a timer is created as a one-time alarm (`one_time`), then
the [`proxy_on_tick`] callback will be called only once after `tick_period`
milliseconds.

Otherwise, the [`proxy_on_tick`] callback is going to be called every
`tick_period` milliseconds until the timer is deleted using
[`proxy_delete_timer`] with the returned unique timer identifier
(`return_timer_id`).

Returned `status` value is:
- `OK` on success.
- `INVALID_MEMORY_ACCESS` when `return_timer_id` points to invalid memory
address.

This function is gated on [`HAS_TIMERS`] host feature.


#### `proxy_set_tick_period_milliseconds`

* params:
  - `i32 (uint32_t) timer_id`
  - `i32 (uint32_t) tick_period`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets a tick period (`tick_period`) in a low-resolution timer `timer_id`.

When set, the host will call [`proxy_on_tick`] every `tick_period`
milliseconds. Setting `tick_period` to `0` disables the timer.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `timer_id`.

This function is gated on [`HAS_TIMERS`] host feature.


#### `proxy_delete_timer`

* params:
  - `i32 (uint32_t) timer_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Deletes previously created timer (`timer_id`).

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `timer_id`.

This function is gated on [`HAS_TIMERS`] host feature.


### Callbacks exposed by the Wasm module

#### `proxy_on_tick`

* params:
  - `i32 (uint32_t) timer_id`
* returns:
  - none

Called on a timer `timer_id` every tick period.

The tick period can be configured using
[`proxy_set_tick_period_milliseconds`].

This function is gated on [`HAS_TIMERS`] host feature.


## Randomness

### Functions exposed by the host

#### `wasi_snapshot_preview1.random_get`

* params:
  - `i32 (uint8_t *) buffer`
  - `i32 (size_t) buffer_size`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Generates `buffer_size` bytes of randomness.

Returned `errno` value is:
- `SUCCESS` on success.
- `INVAL` when the requested `buffer_size` is too large.
- `FAULT` when `buffer` and/or `buffer_size` point to invalid memory
  address.

This function is gated on [`HAS_WASI_PREVIEW1_CORE`] host feature.


## Environment variables

> **Warning**
> Environment variables should be configured for each plugin.
> Exposing the host's environment variables is highly discouraged.


### Functions exposed by the host

#### `wasi_snapshot_preview1.environ_sizes_get`

* params:
  - `i32 (size_t *) return_num_elements`
  - `i32 (size_t *) return_buffer_size`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Returns `return_num_elements` of environment variables, and
`return_buffer_size` sufficient to serialize them and decorators.

Returned `errno` value is:
- `SUCCESS` on success.
- `FAULT` when `return_num_elements` and/or `return_buffer_size`
  point to invalid memory address.

This function is gated on [`HAS_WASI_PREVIEW1_CORE`] host feature.


#### `wasi_snapshot_preview1.environ_get`

* params:
  - `i32 (uint8_t **) return_array`
  - `i32 (uint8_t *) return_buffer`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Returns serialized environment variables.

Returned `errno` value is:
- `SUCCESS` on success.
- `FAULT` when `return_array` and/or `return_buffer` point to
  invalid memory address.

This function is gated on [`HAS_WASI_PREVIEW1_CORE`] host feature.


## Buffers

Access to buffers (listed in [`proxy_buffer_type_t`]) using functions
in this section is restricted to specific callbacks:

- `HTTP_REQUEST_BODY` can be read and modified in
  [`proxy_on_request_body`] (or for as long as request processing
  is paused from it).
- `HTTP_RESPONSE_BODY` can be read and modified in
  [`proxy_on_response_body`] (or for as long as response processing
  is paused from it).
- `DOWNSTREAM_DATA` can be read and modified in
  [`proxy_on_downstream_data`] (or for as long as upstream processing
  is paused from it).
- `UPSTREAM_DATA` can be read and modified in
  [`proxy_on_downstream_data`] (or for as long as downstream processing
  is paused from it).
- `HTTP_CALL_RESPONSE_BODY` can be read in
  [`proxy_on_http_call_response`].
- `GRPC_CALL_MESSAGE` can be read in [`proxy_on_grpc_receive`].
- `PLUGIN_CONFIGURATION` can be read in [`proxy_on_plugin_create`].
- `FOREIGN_FUNCTION_ARGUMENTS` can be read in
  [`proxy_on_foreign_function`].
- `UPSTREAM_CONFIGURATION` can be read in [`proxy_on_configure`].


### Functions exposed by the host

#### `proxy_set_buffer_bytes`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (`[`proxy_buffer_type_t`]`) buffer_id`
  - `i32 (size_t) start`
  - `i32 (size_t) size`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets content of the buffer `buffer_id` of context `context_id` to the provided
value (`value_data`, `value_size`) replacing `size` bytes starting
at `start` in the existing buffer.

The combination of `start` and `size` parameters can be used to perform
prepend (`start=0`, `size=0`), append (`start` larger or equal than the
existing buffer size, may be set to the maximum `size_t` value), inject
and replace (`start` smaller than the existing buffer size) operations.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.
- `BAD_ARGUMENT` for unknown `buffer_id`.
- `NOT_FOUND` when the requested `buffer_id` isn't available.
- `INVALID_MEMORY_ACCESS` when `value_data` and/or `value_size`
  point to invalid memory address.

This function is gated on [`HAS_CORE`] host feature.


#### `proxy_get_buffer_bytes`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (`[`proxy_buffer_type_t`]`) buffer_id`
  - `i32 (size_t) start`
  - `i32 (size_t) max_size`
  - `i32 (uint8_t **) return_value_data`
  - `i32 (size_t *) return_value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves up to `max_size` bytes starting at `start` from the buffer
`buffer_id` of context `context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.
- `BAD_ARGUMENT` for unknown `buffer_id`, or in case of buffer overflow
   due to invalid `start` and/or `max_size` values.
- `NOT_FOUND` when the requested `buffer_id` isn't available.
- `INVALID_MEMORY_ACCESS` when `returned_value_data` and/or
  `returned_value_size` point to invalid memory address.

This function is gated on [`HAS_CORE`] host feature.


#### `proxy_get_buffer_status`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (`[`proxy_buffer_type_t`]`) buffer_id`
  - `i32 (size_t *) return_buffer_size`
  - `i32 (uint32_t *) return_unused`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves size (`return_buffer_size`) of the buffer `buffer_id`
of context `context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.
- `BAD_ARGUMENT` for unknown `buffer_id`.
- `NOT_FOUND` when the requested `buffer_id` isn't available.
- `INVALID_MEMORY_ACCESS` when `return_buffer_size` and/or
  `return_unused` point to invalid memory address.

This function is gated on [`HAS_CORE`] host feature.


## HTTP fields

Access to HTTP fields (listed in [`proxy_map_type_t`]) using
functions in this section is restricted to specific callbacks:

- `HTTP_REQUEST_HEADERS` can be read in [`proxy_on_context_finalize`],
  and read and modified from [`proxy_on_request_headers`]
  (or for as long as request processing is paused from it).
- `HTTP_REQUEST_TRAILERS` can be read in [`proxy_on_context_finalize`],
  and read and modified in [`proxy_on_request_trailers`]
  (or for as long as request processing is paused from it).
  They can be added in [`proxy_on_request_body`], but only when the
  proxied request doesn't have trailers (`end_of_stream` is `true`).
- `HTTP_RESPONSE_HEADERS` can be read in [`proxy_on_context_finalize`],
  and read and modified in [`proxy_on_response_headers`]
  (or for as long as response processing is paused from it).
- `HTTP_RESPONSE_TRAILERS` can be read in [`proxy_on_context_finalize`],
  and read and modified in [`proxy_on_response_trailers`]
  (or for as long as response processing is paused from it).
  They can be added in [`proxy_on_response_body`], but only when the
  proxied response doesn't have trailers (`end_of_stream` is `true`).
- `GRPC_CALL_INITIAL_METADATA` can be read in
  [`proxy_on_grpc_receive_initial_metadata`].
- `GRPC_CALL_TRAILING_METADATA` can be read in
  [`proxy_on_grpc_receive_trailing_metadata`].
- `HTTP_CALL_RESPONSE_HEADERS` can be read in
  [`proxy_on_http_call_response`].
- `HTTP_CALL_RESPONSE_TRAILERS` can be read in
  [`proxy_on_http_call_response`].
- `HTTP_UPSTREAM_RESPONSE_HEADERS` can be read in
  [`proxy_on_next_upstream`].


### Functions exposed by the host

#### `proxy_get_header_map_size`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (size_t *) return_serialized_pairs_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves size (`return_serialized_pairs_size`) of all key-value pairs
from the map `map_id` of HTTP request `stream_context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `INVALID_MEMORY_ACCESS` when `return_serialized_pairs_size` points to
  invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`], [`HAS_HTTP_WITH_BODY`], [`HAS_HTTP_CALLOUTS_BUFFERED`],
[`HAS_HTTP_CALLOUTS_STREAMING`], [`HAS_GRPC_CALLOUTS_BUFFERED`]
or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_get_header_map_pairs`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (uint8_t **) return_serialized_pairs_data`
  - `i32 (size_t *) return_serialized_pairs_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves all key-value pairs from the map `map_id` of HTTP request
`stream_context_id`.

Returned map (`return_serialized_pairs_data`,
`return_serialized_pairs_size`) is [serialized].

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `INVALID_MEMORY_ACCESS` when `return_serialized_pairs_data` and/or
  `return_serialized_pairs_size` point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`], [`HAS_HTTP_WITH_BODY`], [`HAS_HTTP_CALLOUTS_BUFFERED`],
[`HAS_HTTP_CALLOUTS_STREAMING`], [`HAS_GRPC_CALLOUTS_BUFFERED`]
or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_set_header_map_pairs`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (const uint8_t *) serialized_pairs_data`
  - `i32 (size_t) serialized_pairs_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets all key-value pairs in the map `map_id` of HTTP request `stream_context_id`
to the provided [serialized] map (`serialized_pairs_data`,
`serialized_pairs_size`).

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `INVALID_MEMORY_ACCESS` when `serialized_pairs_data` and/or
  `serialized_pairs_size` point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


#### `proxy_get_header_map_value`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (const char *) key_data`
  - `i32 (size_t) key_size`
  - `i32 (uint8_t **) return_value_data`
  - `i32 (size_t *) return_value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves value (`return_value_data`, `return_value_size`) of the key
(`key_data`, `key_value`) from the map `map_id` of HTTP request
`stream_context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `NOT_FOUND` when the requested key was not found.
- `INVALID_MEMORY_ACCESS` when `key_data`, `key_size`,
  `return_value_data` and/or `return_value_size` point to
  invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`], [`HAS_HTTP_WITH_BODY`], [`HAS_HTTP_CALLOUTS_BUFFERED`],
[`HAS_HTTP_CALLOUTS_STREAMING`], [`HAS_GRPC_CALLOUTS_BUFFERED`]
or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_add_header_map_value`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (const char *) key_data`
  - `i32 (size_t) key_size`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Adds key (`key_data`, `key_size`) with value (`value_data`, `value_size`)
to the map `map_id` of HTTP request `stream_context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `INVALID_MEMORY_ACCESS` when `key_data`, `key_size`, `value_data`
  and/or `value_size` point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


#### `proxy_set_header_map_value`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_map_type_t`]`) map_id`
  - `i32 (const char *) key_data`
  - `i32 (size_t) key_size`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Adds or replaces key's (`key_data`, `key_value`) value with the provided
value (`value_data`, `value_size`) in the map `map_id` of HTTP request
`stream_context_id`.

If the `value_data` is `0`, then the key (`key_data`, `key_size`) will be
removed from the map `map_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `map_id`.
- `INVALID_MEMORY_ACCESS` when `key_data`, `key_size`, `value_data`
  and/or `value_size` point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


## Common HTTP and TCP stream operations

### Functions exposed by the host

#### `proxy_continue_stream`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_stream_type_t`]`) stream_type`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Resumes processing of paused `stream_type` in stream `stream_context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `stream_type`.
- `NOT_SUPPORTED` when continuation of the requested `stream_type`
  is not supported.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`], [`HAS_HTTP_WITH_BODY`], [`HAS_TCP_FILTER`]
or [`HAS_TCP_WITH_PAYLOAD`].


#### `proxy_close_stream`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_stream_type_t`]`) stream_type`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Closes or resets `stream_type` in stream `stream_context_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `BAD_ARGUMENT` for unknown `stream_type`.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`], [`HAS_HTTP_WITH_BODY`], [`HAS_TCP_FILTER`]
or [`HAS_TCP_WITH_PAYLOAD`].


#### `proxy_get_status`

* params:
  - `i32 (uint32_t) call_or_stream_id`
  - `i32 (uint32_t *) return_status_code`
  - `i32 (const char **) return_status_message_data`
  - `i32 (size_t *) return_status_message_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves status code (`return_status_code`) and status message
(`return_status_message_data`, `return_status_message_size`) of the HTTP call
`call_or_stream_id` when called from [`proxy_on_http_call_response`]
or gRPC stream or call `call_or_stream_id` when called from
[`proxy_on_grpc_close`].

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `call_or_stream_id`.
- `INVALID_MEMORY_ACCESS` when `return_status_code`,
  `return_status_message_data` and/or `return_status_message_size`
  point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_CALLOUTS_BUFFERED`], [`HAS_HTTP_CALLOUTS_STREAMING`],
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


## TCP streams

> **Note**
> `downstream` refers to the connection between client and proxy,
> `upstream` refers to the connection between proxy and backend.


### Callbacks exposed by the Wasm module

> **Note**
> The same unique `stream_context_id` is shared by
> a pair of `downstream` and `upstream` connections.


#### `proxy_on_new_connection`

* params:
  - `i32 (uint32_t) stream_context_id`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called when a new connection is established.

Plugin must return one of the following values:
- `CONTINUE` to allow the new connection to be established.
- `PAUSE` to pause processing of the new connection.

This function is available if any of the following features is enabled:
[`HAS_TCP_FILTER`] or [`HAS_TCP_WITH_PAYLOAD`].


#### `proxy_on_downstream_data`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (size_t) data_size`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called for each data chunk received from downstream,
even when the processing is paused.

`data_size` represents the total available size of the data that can be
retrieved, and its value will increment if the processing is paused and
data is buffered by the host and not forwarded upstream.

Data (of `data_size`) can be retrieved and/or modified using
[`proxy_get_buffer_bytes`] and/or [`proxy_set_buffer_bytes`]
with `buffer_id` set to `DOWNSTREAM_DATA`.

Paused downstream can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`DOWNSTREAM`.

Plugin must return one of the following values:
- `CONTINUE` to forward `DOWNSTREAM_DATA` buffer upstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_TCP_WITH_PAYLOAD`] host feature.


#### `proxy_on_downstream_connection_close`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_peer_type_t`]`) peer_type`
* returns:
  - none

Called when downstream connection is closed.

The `peer_type` should describe whether this was initiated by a `LOCAL`
or `REMOTE` peer, but this value might also be `UNKNOWN`.

This function is gated on [`HAS_TCP_WITH_PAYLOAD`] host feature.


#### `proxy_on_upstream_data`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (size_t) data_size`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called for each data chunk received from upstream,
even when the processing is paused.

`data_size` represents the total available size of the data that can be
retrieved, and its value will increment if the processing is paused and
data is buffered by the host and not forwarded downstream.

Data (of `data_size`) can be retrieved and/or modified using
[`proxy_get_buffer_bytes`] and/or [`proxy_set_buffer_bytes`]
with `buffer_id` set to `UPSTREAM_DATA`.

Paused upstream can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`UPSTREAM`.

Plugin must return one of the following values:
- `CONTINUE` to forward `UPSTREAM_DATA` buffer downstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_TCP_WITH_PAYLOAD`] host feature.


#### `proxy_on_upstream_connection_close`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_peer_type_t`]`) peer_type`
* returns:
  - none

Called when upstream connection is closed.

The `peer_type` should describe whether this was initiated by a `LOCAL`
or `REMOTE` peer, but this value might also be `UNKNOWN`.

This function is gated on [`HAS_TCP_WITH_PAYLOAD`] host feature.


## HTTP streams

### Callbacks exposed by the Wasm module

> **Note**
> The same unique `stream_context_id` is shared by
> HTTP request and response.


#### `proxy_on_request_headers`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called when HTTP request headers are received from downstream.

All HTTP request headers can be retrieved and/or modified using
[`proxy_get_header_map_pairs`] and/or [`proxy_set_header_map_pairs`]
with `map_id` set to `HTTP_REQUEST_HEADERS`.

Individual HTTP request headers can be retrieved and/or modified using
[`proxy_get_header_map_value`], [`proxy_set_header_map_value`] and/or
[`proxy_add_header_map_value`] with `map_id` set to `HTTP_REQUEST_HEADERS`.

Paused HTTP requests can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_REQUEST`.

Additionally, instead of forwarding the HTTP request to upstream,
a HTTP response can be sent using [`proxy_send_local_response`].

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_REQUEST_HEADERS` fields downstream.
- `PAUSE` to pause processing.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


#### `proxy_on_request_body`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (size_t) body_size`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called for each chunk of HTTP request body received from downstream,
even when the processing is paused.

Request body chunk (of `body_size`) can be retrieved and/or modified
using [`proxy_get_buffer_bytes`] and/or [`proxy_set_buffer_bytes`]
with `buffer_id` set to `HTTP_REQUEST_BODY`.

`body_size` represents the total available size of the body that can be
retrieved, and its value will increment if the processing is paused and
the body is buffered by the host and not forwarded upstream.

Paused HTTP requests can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_REQUEST`.

Additionally, as long as HTTP response headers were not sent downstream,
a HTTP response can be sent using [`proxy_send_local_response`].

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_REQUEST_BODY` buffer upstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_HTTP_WITH_BODY`] host feature.


#### `proxy_on_request_trailers`

* params:
  - `i32 (uint32_t) stream_context_id`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called when HTTP request trailers are received from downstream.

All HTTP request trailers can be retrieved and/or modified using
[`proxy_get_header_map_pairs`] and/or [`proxy_set_header_map_pairs`]
with `map_id` set to `HTTP_REQUEST_TRAILERS`.

Individual HTTP request trailers can be retrieved and/or modified using
[`proxy_get_header_map_value`], [`proxy_set_header_map_value`] and/or
[`proxy_add_header_map_value`] with `map_id` set to `HTTP_REQUEST_TRAILERS`.

Paused HTTP requests can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_REQUEST`.

Additionally, as long as HTTP response headers were not sent downstream,
a HTTP response can be sent using [`proxy_send_local_response`].

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_REQUEST_TRAILERS` fields downstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_HTTP_WITH_BODY`] host feature.


#### `proxy_on_response_headers`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (size_t) status_code`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called when HTTP response headers are received from upstream.

The `status_code` represents the HTTP status code of the response.

All HTTP response headers can be retrieved and/or modified using
[`proxy_get_header_map_pairs`] and/or [`proxy_set_header_map_pairs`]
with `map_id` set to `HTTP_RESPONSE_HEADERS`.

Individual headers can be retrieved and/or modified using
[`proxy_get_header_map_value`], [`proxy_set_header_map_value`] and/or
[`proxy_add_header_map_value`] with `map_id` set to `HTTP_RESPONSE_HEADERS`.

Paused HTTP requests can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_RESPONSE`.

Additionally, instead of forwarding the HTTP response from upstream,
a new HTTP response can be sent using [`proxy_send_local_response`].

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_RESPONSE_HEADERS` fields downstream.
- `PAUSE` to pause processing.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


#### `proxy_on_response_body`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (size_t) body_size`
  - `i32 (bool) end_of_stream`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called for each chunk of HTTP response body received from upstream,
even when the processing is paused.

Response body chunk (of `body_size`) can be retrieved and/or modified
using [`proxy_get_buffer_bytes`] and/or [`proxy_set_buffer_bytes`]
with `buffer_id` set to `HTTP_RESPONSE_BODY`.

`body_size` represents the total available size of the body that can be
retrieved, and its value will increment if the processing is paused and
the body is buffered by the host and not forwarded downstream.

Paused HTTP responses can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_RESPONSE`.

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_RESPONSE_BODY` buffer downstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_HTTP_WITH_BODY`] host feature.


#### `proxy_on_response_trailers`

* params:
  - `i32 (uint32_t) stream_context_id`
* returns:
  - `i32 (`[`proxy_action_t`]`) action`

Called when HTTP response trailers are received from upstream.

All HTTP response trailers can be retrieved and/or modified using
[`proxy_get_header_map_pairs`] and/or [`proxy_set_header_map_pairs`]
with `map_id` set to `HTTP_RESPONSE_TRAILERS`.

Individual trailers can be retrieved and/or modified using
[`proxy_get_header_map_value`], [`proxy_set_header_map_value`] and/or
[`proxy_add_header_map_value`] with `map_id` set to `HTTP_RESPONSE_TRAILERS`.

Paused HTTP requests can be resumed using [`proxy_continue_stream`]
or closed using [`proxy_close_stream`] with `stream_type` set to
`HTTP_REQUEST`.

Plugin must return one of the following values:
- `CONTINUE` to forward `HTTP_RESPONSE_TRAILERS` fields downstream.
- `PAUSE` to pause processing.

This function is gated on [`HAS_HTTP_WITH_BODY`] host feature.


#### Upstream callbacks

The host may expose upstream servers configuration to the plugin using    
[`proxy_get_buffer_bytes`] with `buffer_id` set to `UPSTREAM_CONFIGURATION`,
which can be retrieved during [`proxy_on_configure`].

> **Note**
> The serialization format of the `UPSTREAM_CONFIGURATION` buffer is
> host-defined, as different proxies support different server parameters.


The following callbacks are invoked during upstream processing:


#### `proxy_on_upstream_select`

* params:
  - `i32 (uint32_t) stream_context_id`
* returns:
  - none

Called when the host is choosing an upstream for the HTTP request.

During the callback `proxy_set_upstream` can be invoked to select an
upstream. If no upstream is selected, the host will select an upstream.

Can be called multiple times depending on whether the selected upstream
could be reached, if it responded with a valid response and how many 
attempts are allowed.

Forwarding to another upstream can be aborted by calling `proxy_send_local_response`.


#### `proxy_on_next_upstream`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (uint32_t) status_code`
* returns:
  - none

The host may invoke this callback when upstream responds with a special HTTP status
code (status >= 300). 

`status_code` is the HTTP status code of the upstream response.

All upstream response headers can be retrieved using
[`proxy_get_header_map_pairs`] with `map_id` set to `HTTP_UPSTREAM_RESPONSE_HEADERS`.

Individual upstream response headers can be retrieved using
[`proxy_get_header_map_value`] with `map_id` set to `HTTP_UPSTREAM_RESPONSE_HEADERS`.

During this callback `proxy_accept_upstream_response` can be called to accept the 
current response and forward it downstream.


#### `proxy_on_upstream_info`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (`[`proxy_last_upstream_state`]`) last_state`
* returns:
  - none

Called each time the host finishes an attempt to get a response
from an upstream.

Serves for retrieving information about the last upstream attempt.
Information can be retrieved by getting the `upstream.*` properties.

The general state of the last attempt is provided by the `last_state`
- `FAILED` - upstream could not be contacted or sent an invalid response
- `OK` - upstream sent a valid response


### Functions exposed by the host

#### `proxy_send_local_response`

* params:
  - `i32 (uint32_t) stream_context_id`
  - `i32 (uint32_t) status_code`
  - `i32 (const char *) status_code_details_data`
  - `i32 (size_t) status_code_details_size`
  - `i32 (const uint8_t *) body_data`
  - `i32 (size_t) body_size`
  - `i32 (const uint8_t *) serialized_headers_data`
  - `i32 (size_t) serialized_headers_size`
  - `i32 (uint32_t) grpc_status`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sends HTTP response with body (`body_data`, `body_size`) and
[serialized] headers (`serialized_headers_data`,
`serialized_headers_size`) for HTTP request `stream_context_id`.

This can be used as long as HTTP response headers were not sent downstream.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_context_id`.
- `INVALID_MEMORY_ACCESS` when `status_code_details_data`,
  `status_code_details_size`, `body_data`, `body_size`,
  `serialized_headers_data` and/or `serialized_headers_size`
  point to invalid memory address.

This function is available if any of the following features is enabled:
[`HAS_HTTP_HEADERS`] or [`HAS_HTTP_WITH_BODY`].


#### `proxy_set_upstream`

* params:
  - `i32 (const char *) address_data`
  - `i32 (size_t) address_size`
  - `i32 (uint32_t) port`
  - `i32 (uint32_t) tls`
  - `i32 (const char *) sni_data`
  - `i32 (size_t) sni_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets the upstream peer address for the current HTTP request.

`address_data` must be a valid IPv4 or IPv6 address in text form
(e.g. `192.168.1.1` or `::1`).

`tls` selects the transport used for the upstream connection:
- `0` — plain TCP (`http://`).
- `1` — TLS (`https://`). 

`sni_data` and `sni_size` describe the optional TLS Server Name
Indication value sent during the TLS handshake. If `sni_size` is `0`,
no plugin-provided SNI is set and the host's default SNI resolution
applies. The SNI has no effect when `tls` is `0`.

This can be used only in `proxy_on_upstream_select`.

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` when `address_data` is not a valid IP address, `port`
  greater than `65535`, `tls` is not `0` or `1`, or an upstream was
  already set for this invocation of `proxy_on_upstream_select`.
- `INVALID_MEMORY_ACCESS` when `address_data`, `address_size`,
  `sni_data` or `sni_size` point to invalid memory address.


#### `proxy_accept_upstream_response`

* params:
- none
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Accepts the last received upstream response and forwards it downstream.

This can be used only in `proxy_on_next_upstream`.

Returned `status` value is:
- `OK` on success.


#### `proxy_get_upstream_timeouts`

* params:
  - `i32 (uint32_t *) return_connect_timeout`
  - `i32 (uint32_t *) return_send_timeout`
  - `i32 (uint32_t *) return_read_timeout`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves currently set timeouts:
- timeout for connecting to the upstream server (`return_connect_timeout`)
- timeout for sending the request to the upstream server, between 
successive write operations (`return_send_timeout`)
- timeout for reading the response from the upstream server, between 
successive read operations (`return_read_timeout`)

This can be used only in `proxy_on_upstream_select`, 
`proxy_on_next_upstream` or `proxy_on_upstream_info`.

Returned `status` value is:
- `OK` on success.
- `INVALID_MEMORY_ACCESS` when `return_connect_timeout`, 
  `return_send_timeout` or `return_read_timeout`
  point to invalid memory address.


#### `proxy_set_upstream_timeouts`

* params:
- `i32 (uint32_t) connect_timeout`
- `i32 (uint32_t) send_timeout`
- `i32 (uint32_t) read_timeout`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets timeouts for upstream proxying for the current HTTP request.
To skip setting a certain timeout, value 0 is used.

This can be used only in `proxy_on_upstream_select`.

Returned `status` value is:
- `OK` on success.


## HTTP calls

### Functions exposed by the host

#### `proxy_http_call`

* params:
  - `i32 (uint32_t) parent_context_id`
  - `i32 (const char *) upstream_name_data`
  - `i32 (size_t) upstream_name_size`
  - `i32 (const uint8_t *) serialized_headers_data`
  - `i32 (size_t) serialized_headers_size`
  - `i32 (const uint8_t *) body_data`
  - `i32 (size_t) body_size`
  - `i32 (const uint8_t *) serialized_trailers_data`
  - `i32 (size_t) serialized_trailers_size`
  - `i32 (uint32_t) timeout`
  - `i32 (uint32_t *) return_call_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sends HTTP request with [serialized] headers (`serialized_headers_data`,
`serialized_headers_size`), `body`, and [serialized] trailers
(`serialized_trailers_data`, `serialized_trailers_size`)
to upstream (`upstream_name_data`, `upstream_name_size`).

The response will be associated with `parent_context_id` (either
`plugin_context_id` or `stream_context_id`) and bound to its lifetime.

[`proxy_on_http_call_response`] will be called with `return_call_id`
when the response is received by the host, or after the `timeout`.

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for unknown `upstream`, or when `headers` are missing
  required `:authority`, `:method` and/or `:path` values.
- `INTERNAL_FAILURE` when the host failed to send the requested HTTP call.
- `INVALID_MEMORY_ACCESS` when `upstream_data`, `upstream_size`,
  `serialized_headers_data`, `serialized_headers_size` `body_data`,
  `body_size`, `serialized_trailers_data`, `serialized_trailers_size`
  and/or `return_call_id` point to invalid memory address.

This function is gated on [`HAS_HTTP_CALLOUTS_BUFFERED`] host feature.


### Callbacks exposed by the Wasm module

#### `proxy_on_http_call_response`

* params:
  - `i32 (uint32_t) call_id`
  - `i32 (size_t) status_code`
  - `i32 (size_t) body_size`
  - `i32 (size_t) has_trailers`
* returns:
  - none

Called when HTTP response for `call_id` sent using
[`proxy_http_call`] is received.

The `status_code` represents the HTTP status code of the response.

Note that `status_code=0` means the HTTP call failed.

All HTTP response headers can be retrieved using
[`proxy_get_header_map_pairs`] or individually using
[`proxy_get_header_map_value`] with `map_id` set to
`HTTP_CALL_RESPONSE_HEADERS`.

Response body (of `body_size`) can be retrieved using
[`proxy_get_buffer_bytes`] with `buffer_id` set to
`HTTP_RESPONSE_BODY`.

All HTTP response trailers can be retrieved using
[`proxy_get_header_map_pairs`] or individually using
[`proxy_get_header_map_value`] with `map_id` set to
`HTTP_CALL_RESPONSE_TRAILERS`.

The presence of trailers is indicated by `has_trailers=1`.

This function is gated on [`HAS_HTTP_CALLOUTS_BUFFERED`] host feature.


## gRPC calls

### Functions exposed by the host

#### `proxy_grpc_call`

* params:
  - `i32 (uint32_t) parent_context_id`
  - `i32 (const char *) upstream_name_data`
  - `i32 (size_t) upstream_name_size`
  - `i32 (const char *) service_name_data`
  - `i32 (size_t) service_name_size`
  - `i32 (const char *) method_name_data`
  - `i32 (size_t) method_name_size`
  - `i32 (const uint8_t *) serialized_initial_metadata_data`
  - `i32 (size_t) serialized_initial_metadata_size`
  - `i32 (const uint8_t *) message_data`
  - `i32 (size_t) message_size`
  - `i32 (uint32_t) timeout`
  - `i32 (uint32_t *) return_call_id`
 * returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sends gRPC message (`message_data`, `message_size`) with [serialized]
initial metadata (`serialized_initial_metadata_data`,
`serialized_initial_metadata_size`)
to gRPC method (`method_name_data`, `method_name_size`)
on gRPC service (`service_name_data`, `service_name_size`)
on upstream (`upstream_name_data`, `upstream_name_size`).

The response will be associated with `parent_context_id` (either
`plugin_context_id` or `stream_context_id`) and bound to its lifetime.

[`proxy_on_grpc_receive`] or [`proxy_on_grpc_close`] will be called
with `return_call_id` when the response is received by the host, or
after the `timeout`.

`return_call_id` can also be used to cancel the outstanding request
using [`proxy_grpc_cancel`] or close it using [`proxy_grpc_close`].

Returned `status` value is:
- `OK` on success.
- `PARSE_FAILURE` for unknown `upstream`.
- `INTERNAL_FAILURE` when the host failed to send a gRPC call.
- `INVALID_MEMORY_ACCESS` when `upstream_data`, `upstream_size`,
  `service_name_data`, `service_name_size` `method_name_data`,
  `method_name_size`, `serialized_initial_metadata_data`,
  `serialized_initial_metadata_size`, `message_data`, `message_size`
  and/or `return_call_id` point to invalid memory address.

This function is gated on [`HAS_GRPC_CALLOUTS_BUFFERED`] host feature.


#### `proxy_grpc_stream`

* params:
  - `i32 (uint32_t) parent_context_id`
  - `i32 (const char *) upstream_name_data`
  - `i32 (size_t) upstream_name_size`
  - `i32 (const char *) service_name_data`
  - `i32 (size_t) service_name_size`
  - `i32 (const char *) method_name_data`
  - `i32 (size_t) method_name_size`
  - `i32 (const uint8_t *) serialized_initial_metadata_data`
  - `i32 (size_t) serialized_initial_metadata_size`
  - `i32 (uint32_t *) return_stream_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Opens gRPC stream with [serialized] initial metadata
(`serialized_initial_metadata_data`, `serialized_initial_metadata_size`)
to gRPC method (`method_name_data`, `method_name_size`)
on gRPC service (`service_name_data`, `service_name_size`)
on upstream (`upstream_name_data`, `upstream_name_size`).

gRPC messages can be sent on this stream using [`proxy_grpc_send`]
with `return_stream_id`.

The response will be associated with `parent_context_id` (either
`plugin_context_id` or `stream_context_id`) and bound to its lifetime.

[`proxy_on_grpc_receive`] or [`proxy_on_grpc_close`] will be called
with `return_stream_id` when the response is received by the host,
or after the `timeout`.

`return_stream_id` can also be used to cancel outstanding gRPC messages
using [`proxy_grpc_cancel`] or close this gRPC stream using
[`proxy_grpc_close`].

Returned `status` value is:
- `OK` on success.
- `PARSE_FAILURE` for unknown `upstream`.
- `INTERNAL_FAILURE` when the host failed to open gRPC stream.
- `INVALID_MEMORY_ACCESS` when `upstream_data`, `upstream_size`,
  `service_name_data`, `service_name_size` `method_name_data`,
  `method_name_size`, `serialized_initial_metadata_data`,
  `serialized_initial_metadata_size` and/or `return_stream_id`
  point to invalid memory address.

This function is gated on [`HAS_GRPC_CALLOUTS_STREAMING`] host feature.


#### `proxy_grpc_send`

* params:
  - `i32 (uint32_t) stream_id`
  - `i32 (const uint8_t *) message_data`
  - `i32 (size_t) message_size`
  - `i32 (bool) end_stream`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sends gRPC message (`message_data`, `message_size`) on the gRPC stream
`stream_id` previously established using [`proxy_grpc_stream`].

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for invalid `stream_id`.
- `UNKNOWN_RESOURCE_ID` for unknown `stream_id`.
- `INVALID_MEMORY_ACCESS` when `message_data` and/or `message_size`
  point to invalid memory address.

This function is gated on [`HAS_GRPC_CALLOUTS_STREAMING`] host feature.


#### `proxy_grpc_cancel`

* params:
  - `i32 (uint32_t) call_or_stream_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Cancels `call_or_stream_id` previously started using
[`proxy_grpc_call`] or [`proxy_grpc_stream`].

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for invalid `call_or_stream_id`.
- `UNKNOWN_RESOURCE_ID` for unknown `call_or_stream_id`.

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_grpc_close`

* params:
  - `i32 (uint32_t) call_or_stream_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Closes `call_or_stream_id` previously started using
[`proxy_grpc_call`] or [`proxy_grpc_stream`].

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for invalid `call_or_stream_id`.
- `UNKNOWN_RESOURCE_ID` for unknown `call_or_stream_id`.

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


### Callbacks exposed by the Wasm module

#### `proxy_on_grpc_receive_initial_metadata`

* params:
  - `i32 (uint32_t) call_id`
* returns:
  - none

Called when initial gRPC metadata for `call_id` opened using
[`proxy_grpc_call`] or [`proxy_grpc_stream`] is received.

All metadata pairs can be retrieved using [`proxy_get_header_map_pairs`]
or individually using [`proxy_get_header_map_value`] with `map_id` set to
`GRPC_CALL_INITIAL_METADATA`.

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_on_grpc_receive`

* params:
  - `i32 (uint32_t) call_id`
  - `i32 (size_t) message_size`
* returns:
  - none

Called when the response gRPC message for `call_id` sent using
[`proxy_grpc_call`] or [`proxy_grpc_send`] is received.

Message (of `message_size`) can be retrieved using
[`proxy_get_buffer_bytes`] with `buffer_id` set to `GRPC_CALL_MESSAGE`.

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_on_grpc_receive_trailing_metadata`

* params:
  - `i32 (uint32_t) call_id`
* returns:
  - none

Called when trailing gRPC metadata for `call_id` opened using
[`proxy_grpc_call`] or [`proxy_grpc_stream`] is received.

All metadata pairs can be retrieved using [`proxy_get_header_map_pairs`]
or individually using [`proxy_get_header_map_value`] with `map_id` set to
`GRPC_CALL_TRAILING_METADATA`.

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


#### `proxy_on_grpc_close`

* params:
  - `i32 (uint32_t) call_id`
  - `i32 (uint32_t) status_code`
* returns:
  - none

Called when gRPC call or stream `call_id` opened using
[`proxy_grpc_call`] or [`proxy_grpc_stream`] is received.

gRPC status message can be retrieved using [`proxy_get_status`].

This function is available if any of the following features is enabled:
[`HAS_GRPC_CALLOUTS_BUFFERED`] or [`HAS_GRPC_CALLOUTS_STREAMING`].


## Shared Key-Value Store

> **Note**
> The default pre-opened key-value store can be accessed using `kvstore_id=0`.


### Functions exposed by the host

#### `proxy_open_kvstore`

* params:
  - `i32 (const char*) kvstore_name_data`
  - `i32 (size_t) kvstore_name_size`
  - `i32 (bool) create_if_not_exist`
  - `i32 (uint32_t*) return_kvstore_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Opens named key-value store (`kvstore_name_data`, `kvstore_name_size`).

If `create_if_not_exist` is `true` and there is no shared key-value store with
the given name, then a new store will be created.

Key's value can be set using `proxy_set_shared_data` and retrieved using
`proxy_get_shared_data` from the key-value store using returned unique key-value
store identifier (`return_kvstore_id`).

Returned `status` value is:
- `OK` on success when opening existing key-value store.
- `CREATED` on success when a key-value store with the given name was created.
- `NOT_FOUND` when `create_if_not_exist` is `false` and no shared key-value
  store with the given name exists.
- `INVALID_MEMORY_ACCESS` when `kvstore_name_data`, `kvstore_name_size`
  and/or `return_kvstore_id` point to invalid memory address.

This function is gated on [`HAS_KEY_VALUE_STORES`] host feature.


#### `proxy_set_shared_data`

* params:
  - `i32 (uint32_t) kvstore_id`
  - `i32 (const char *) key_data`
  - `i32 (size_t) key_size`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
  - `i32 (uint32_t) cas`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets shared data identified by the key (`key_data`, `key_value`)
to the value (`value_data`, `value_size`) in key-value store `kvstore_id`.

If the `value_data` is `0`, then the key (`key_data`, `key_size`) will be
deleted from the shared key-value store (`kvstore_id`).

If the compare-and-swap value (`cas`) is set to a non-zero value,
then it must match the host's compare-and-swap value in order for
the update to succeed.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `kvstore_id`.
- `CAS_MISMATCH` when `cas` doesn't match host's compare-and-swap
  value.
- `INVALID_MEMORY_ACCESS` when `key_data`, `key_size`, `value_data`,
  `value_size` and/or `cas` point to invalid memory address.

This function is gated on [`HAS_KEY_VALUE_STORES`] host feature.


#### `proxy_get_shared_data`

* params:
  - `i32 (uint32_t) kvstore_id`
  - `i32 (const char *) key_data`
  - `i32 (size_t) key_size`
  - `i32 (uint8_t **) return_value_data`
  - `i32 (size_t *) return_value_size`
  - `i32 (uint32_t *) return_cas`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Returns shared value (`return_value`) identified by the key (`key_data`,
`key_value`) in key-value store `kvstore_id`.

The `return_value=0` can be used to check the existence of the key
(`key_data`, `key_value`) without retrieving its value.

The compare-and-swap value (`return_cas`) can be used for atomically
updating this value using [`proxy_set_shared_data`].

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `kvstore_id`.
- `NOT_FOUND` when the requested key was not found.
- `INVALID_MEMORY_ACCESS` when `key_data`, `key_size`,
  `return_value_data`, `return_value_size` and/or `return_cas`
  point to invalid memory address.

This function is gated on [`HAS_KEY_VALUE_STORES`] host feature.


#### `proxy_delete_kvstore`

* params:
  - `i32 (uint32_t) kvstore_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Deletes previously created shared key-value store (`kvstore_id`).

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `kvstore_id`.

This function is gated on [`HAS_KEY_VALUE_STORES`] host feature.


## Shared Queues

> **Note**
> The default pre-opened shared queue can be accessed using `queue_id=0`.


### Functions exposed by the host

#### `proxy_open_shared_queue`

* params:
  - `i32 (const char *) queue_name_data`
  - `i32 (size_t) queue_name_size`
  - `i32 (bool) create_if_not_exist`
  - `i32 (uint32_t *) return_queue_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Opens named queue (`queue_name_data`, `queue_name_size`).

If `create_if_not_exist` is `true` and there is no shared queue with
the given name, then it will be created.

Items can be enqueued/dequeued on the opened queue using
[`proxy_enqueue_shared_queue`] and/or [`proxy_dequeue_shared_queue`]
with `return_queue_id`.

Returned `status` value is:
- `OK` on success when opening existing queue.
- `CREATED` on success when a queue with the given name was created.
- `NOT_FOUND` when `create_if_not_exist` is `false` and no shared queue
  with the given name exists.
- `INVALID_MEMORY_ACCESS` when `vm_id_data`, `vm_id_size`, `name_data`,
  `name_size` and/or `return_queue_id` point to invalid memory address.

This function is gated on [`HAS_SHARED_QUEUES`] host feature.


#### `proxy_enqueue_shared_queue`

* params:
  - `i32 (uint32_t) queue_id`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Adds item (`value_data`, `value_size`) to the end of the queue
`queue_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `queue_id`.
- `INVALID_MEMORY_ACCESS` when `value_data` and/or `value_size` point
  to invalid memory address.

This function is gated on [`HAS_SHARED_QUEUES`] host feature.


#### `proxy_dequeue_shared_queue`

* params:
  - `i32 (uint32_t) queue_id`
  - `i32 (uint8_t **) return_value_data`
  - `i32 (size_t *) return_value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves value (`return_value_data`, `return_value_size`) from
the front of the queue `queue_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `queue_id`.
- `EMPTY` when there is nothing to dequeue from the requested queue.
- `INVALID_MEMORY_ACCESS` when `return_value_data`
  and/or `return_value_size` point to invalid memory address.

This function is gated on [`HAS_SHARED_QUEUES`] host feature.


#### `proxy_delete_shared_queue`

* params:
  - `i32 (uint32_t) queue_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Deletes previously created shared queue (`queue_id`).
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `queue_id`.

This function is gated on [`HAS_SHARED_QUEUES`] host feature.


### Callbacks exposed by the Wasm module

#### `proxy_on_queue_ready`
* params:
  - `i32 (uint32_t) queue_id`
* returns:
  - none

Called when a new item is enqueued on the queue `queue_id`.

This function is gated on [`HAS_SHARED_QUEUES`] host feature.


## Metrics

### Functions exposed by the host

#### `proxy_define_metric`

* params:
  - `i32 (`[`proxy_metric_type_t`]`) metric_type`
  - `i32 (const char *) name_data`
  - `i32 (size_t) name_size`
  - `i32 (uint32_t *) return_metric_id`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Defines a new metric of type `metric_type` with a name (`name_data`,
`name_size`).

Its value can be modified and/or retrieved using
[`proxy_record_metric`], [`proxy_increment_metric`]
and/or [`proxy_get_metric`] with `return_metric_id`.

Returned `status` value is:
- `OK` on success.
- `BAD_ARGUMENT` for unknown `metric_type`.
- `INVALID_MEMORY_ACCESS` when `name_data`, `name_size`
  and/or `return_metric_id` point to invalid memory address.

This function is gated on [`HAS_METRICS`] host feature.


#### `proxy_record_metric`

* params:
  - `i32 (uint32_t) metric_id`
  - `i64 (uint64_t) value`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets metric `metric_id` to the `value`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `metric_id`.

This function is gated on [`HAS_METRICS`] host feature.


#### `proxy_increment_metric`

* params:
  - `i32 (uint32_t) metric_id`
  - `i64 (int64_t) delta`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Changes metric `metric_id` by the `delta`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `metric_id`.
- `BAD_ARGUMENT` when the requested `delta` cannot be applied to
  `metric_id` (e.g. trying to decrement counter).

This function is gated on [`HAS_METRICS`] host feature.


#### `proxy_get_metric`

* params:
  - `i32 (uint32_t) metric_id`
  - `i32 (uint64_t *) return_value`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves `return_value` of the metric `metric_id`.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `metric_id`.
- `INVALID_MEMORY_ACCESS` when `return_value` points to invalid memory
  address.

This function is gated on [`HAS_METRICS`] host feature.


## Properties

> **Warning**
> Properties are implementation-dependent and not stable across
> different versions of the same host.


### Functions exposed by the host

#### `proxy_get_property`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (const uint8_t *) path_data`
  - `i32 (size_t) path_size`
  - `i32 (uint8_t **) return_value_data`
  - `i32 (size_t *) return_value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Retrieves value (`return_value_data`, `return_value_size`)
of the property (`path_data`, `path_size`) of context `context_id`.

`path_data` is a [serialized] list of path segments.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.
- `NOT_FOUND` when there was no property found at the requested `path`.
- `SERIALIZATION_FAILURE` when host failed to serialize property.
- `INVALID_MEMORY_ACCESS` when `path_data`, `path_size`,
  `return_value_data` and/or `return_value_size` point to invalid
  memory address.

This function is gated on [`HAS_PROPERTIES`] host feature.


#### `proxy_set_property`

* params:
  - `i32 (uint32_t) context_id`
  - `i32 (const uint8_t *) path_data`
  - `i32 (size_t) path_size`
  - `i32 (const uint8_t *) value_data`
  - `i32 (size_t) value_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Sets value of the property (`path_data`, `path_size`) to the provided
value (`value_data`, `value_size`) in context `context_id`.

`path_data` is a [serialized] list of path segments.

Returned `status` value is:
- `OK` on success.
- `UNKNOWN_RESOURCE_ID` for unknown `context_id`.
- `NOT_FOUND` when there was no property found at the requested `path`.
- `INVALID_MEMORY_ACCESS` when `path_data`, `path_size`, `value_data`
  and/or `value_size` point to invalid memory address.

This function is gated on [`HAS_PROPERTIES`] host feature.


### Well-known properties

> **Warning**
> Properties are implementation-dependent and not stable across
> different versions of the same host.
> When targeting a specific host implementation (discouraged),
> please refer to its official documentation for a complete list
> of supported properties.


#### Proxy-Wasm properties

* `plugin_name` (string) - plugin name
* `plugin_root_id` (string) - plugin root ID
* `plugin_vm_id` (string) - plugin VM ID


#### Downstream connection properties

* `connection.id` (uint) - connection ID
* `source.address` (string) - remote address
* `source.port` (int) - remote port
* `destination.address` (string) - local address
* `destination.port` (int) - local port
* `connection.tls_version` (string) - TLS version
* `connection.requested_server_name` (string) - TLS SNI
* `connection.mtls` (bool) - true if the TLS client certificate was validated
* `connection.subject_local_certificate` (string) - subject of
  the local certificate
* `connection.subject_peer_certificate` (string) - subject of
  the peer certificate
* `connection.dns_san_local_certificate` (string) - first DNS entry in
  the local certificate
* `connection.dns_san_peer_certificate` (string) - first DNS entry in
  the the peer certificate
* `connection.uri_san_local_certificate` (string) - first URI entry in
  the local certificate
* `connection.uri_san_peer_certificate` (string) - first URI entry in
  the peer certificate
* `connection.sha256_peer_certificate_digest` (string) - SHA256 digest of
  the peer certificate


#### Upstream connection properties

* `upstream.address` (string) - remote address and port
* `upstream.status` (int) - status code of the last upstream response
* `upstream.connect_time` (uint) - time to establish a connection to the 
  upstream server in milliseconds
* `upstream.response_time` (uint) - time to receive a full response from
  the upstream server in milliseconds
* `upstream.header_time` (uint) - time to receive response headers from 
  the upstream server in milliseconds
* `upstream.local_address` (string) - local address
* `upstream.local_port` (int) - local port
* `upstream.tls_version` (string) - TLS version
* `upstream.subject_local_certificate` (string) - subject of
  the local certificate
* `upstream.subject_peer_certificate` (string) - subject of
  the peer certificate
* `upstream.dns_san_local_certificate` (string) - first DNS entry in
  the local certificate
* `upstream.dns_san_peer_certificate` (string) - first DNS entry in
  the peer certificate
* `upstream.uri_san_local_certificate` (string) - first URI entry in
  the local certificate
* `upstream.uri_san_peer_certificate` (string) - first URI entry in
  the peer certificate
* `upstream.sha256_peer_certificate_digest` (string) - SHA256 digest of
  the peer certificate


#### HTTP request properties

* `request.protocol` (string) - HTTP version
  (`HTTP/1.0`, `HTTP/1.1`, `HTTP/2`, `HTTP/3`)
* `request.time` (timestamp) - time of the first byte received
* `request.duration` (duration) - total duration of the HTTP request
* `request.size` (int) - size of the HTTP request body
* `request.total_size` (int) - total size of the HTTP request
  (including HTTP headers and trailers)


#### HTTP response properties

* `response.size` (int) - size of the HTTP response body
* `response.total_size` (int) - total size of the HTTP response
  (including HTTP headers and trailers)


## Foreign function interface (FFI)

### Functions exposed by the host

#### `proxy_call_foreign_function`

* params:
  - `i32 (const char *) name_data`
  - `i32 (size_t) name_size`
  - `i32 (const uint8_t *) arguments_data`
  - `i32 (size_t) arguments_size`
  - `i32 (uint8_t **) return_results_data`
  - `i32 (size_t *) return_results_size`
* returns:
  - `i32 (`[`proxy_status_t`]`) status`

Calls registered foreign function (`name_data`, `name_size`)
with arguments (`arguments_data`, `arguments_size`).

Return value(s) (`return_results_data`, `return_results_size`)
are optional.

Returned `status` value is:
- `OK` on success.
- `NOT_FOUND` when the requested function was not found.
- `INVALID_MEMORY_ACCESS` when `name_data`, `name_size`,
  `arguments_data`, `arguments_size`, `return_results_data`
  and/or `return_results_size` point to invalid memory address.

This function is gated on [`HAS_CUSTOM_FUNCTIONS`] host feature.


### Callbacks exposed by the Wasm module

#### `proxy_on_foreign_function`

* params:
  - `i32 (uint32_t) plugin_context_id`
  - `i32 (uint32_t) function_id`
  - `i32 (size_t) arguments_size`
* returns:
  - none

Called when a registered foreign callback `function_id` is called.

Its arguments (of `arguments_size`) can be retrieved using
[`proxy_get_buffer_bytes`] with `buffer_id` set to
`FOREIGN_FUNCTION_ARGUMENTS`.

This function is gated on [`HAS_CUSTOM_FUNCTIONS`] host feature.


## Unimplemented WASI functions

Various unimplemented WASI functions that are expected to be present
when the Wasm module is compiled for the `wasm32-wasi` target.


### Functions exposed by the host

#### `wasi_snapshot_preview1.args_sizes_get`

* params:
  - `i32 (size_t *) return_argc`
  - `i32 (size_t *) return_argv_buffer_size`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

Hosts must write `0` to both output arguments to prevent
[`wasi_snapshot_preview1.args_get`] from being called.

Returned `errno` value is:
- `SUCCESS` on success.
- `FAULT` when `return_argc` and/or `return_argv_buffer_size` point to
  invalid memory address.

This function is always supported.


#### `wasi_snapshot_preview1.args_get`

* params:
  - `i32 (uint8_t **) return_argv`
  - `i32 (uint8_t *) return_argv_size`
* returns:
  - `i32 (`[`wasi_errno_t`]`) errno`

This function should not be called if zero sizes were returned
in [`wasi_snapshot_preview1.args_sizes_get`].

Returned `errno` value is:
- `SUCCESS` on success.

This function is always supported.


#### `wasi_snapshot_preview1.proc_exit`

* params:
  - `i32 (uint32_t) exit_code`
* returns:
  - none

This function is never called.


# Serialization

> **Note**
> The encoding of integers is little-endian.


#### List with host features

A non-empty feature list is serialized as:
- 32-bit integer containing the number of features in the list,
- a series of pairs of 32-bit integers containing the feature identifier
  and its value.

An empty map may be represented either as an empty value (`size=0`), or as
a single `0x00` byte (`size=1`).


#### Maps with HTTP fields and/or gRPC metadata

Non-empty maps are serialized as:
- 32-bit integer containing the number of keys in the map,
- a series of pairs of 32-bit integers containing length of key and value,
- a series of pairs of byte sequences containing key and value, with each
  key and value byte sequence terminated by a `NULL` (`0x00`) character.

e.g. the map `{{"a": "1"}, {"b": "22"}}` would be serialized as:
- `0x02`,
- `0x01`, `0x01`, `0x01`, `0x02`,
- `0x61`, `0x00`, `0x49`, `0x00`, `0x62`, `0x00`, `0x50`, `0x50`, `0x00`.

An empty map may be represented either as an empty value (`size=0`), or as
a single `0x00` byte (`size=1`).

#### Property path names

Path data for the [proxy_get_property] and [property_set_property] hostcalls
consists of a sequence of path segments. The path segments are separated by
`NULL` (`0x00`) characters.

e.g. the path segments `["foo", "bar"]` would be serialized as:
-  `0x66`, `0x6f`, `0x6f`, `0x00`, `0x62`, `0x61`, `0x72`

Host implementations should tolerate a `NULL` character at the end of the
combined path data string, if present.


# Security Considerations

## External resources

Hosts should maintain a list of external resources (e.g. upstream hosts)
that each plugin instance can communicate with.


## Memory and CPU limits

Hosts should enforce limits on memory usage and maximum CPU time that
plugins can consume during each invocation.


## Plugin crashes

In case of a crashing WasmVM (e.g. because of a bug in Proxy-Wasm Plugin),
the host should log the information about the crash, including stacktrace,
and create a new instance of a WasmVM and the Proxy-Wasm Plugin.

The number of crashes should be tracked and rate-limited to prevent entering
the crash-loop, when new instances keep crashing and creation of new WasmVMs
is consuming too much resources leading to a denial of service (DoS).

Upon reaching the limit, the host should reject new connections and/or requests
that rely on the broken plugin, returning errors to clients, unless the plugin
is optional, in which case its execution may be skipped.


## Effective context changes

Plugins can change the effective context to a different connection/request.

Hosts should be aware of this, and might limit the ability to perform context
changes to unrelated connections/requests.


# Types

#### `proxy_log_level_t`

- `TRACE` = `0`
- `DEBUG` = `1`
- `INFO` = `2`
- `WARN` = `3`
- `ERROR` = `4`
- `CRITICAL` = `5`


#### `proxy_status_t`

- `OK` = `0`
- `NOT_FOUND` = `1`
- `BAD_ARGUMENT` = `2`
- `SERIALIZATION_FAILURE` = `3`
- `PARSE_FAILURE` = `4`
- `INVALID_MEMORY_ACCESS` = `6`
- `EMPTY` = `7`
- `CAS_MISMATCH` = `8`
- `INTERNAL_FAILURE` = `10`
- `NOT_SUPPORTED` = `12`
- `UNKNOWN_RESOURCE_ID` = `13`
- `CREATED` = `14`
- `FAILED` = `15`
- `DUPLICATE_ID` = `16`
- `REFUSED` = `17`
- `PENDING` = `18`
- `GOAWAY` = `19`


#### `proxy_action_t`

- `CONTINUE` = `0`
- `PAUSE` = `1`


#### `proxy_buffer_type_t`

- `HTTP_REQUEST_BODY` = `0`
- `HTTP_RESPONSE_BODY` = `1`
- `DOWNSTREAM_DATA` = `2`
- `UPSTREAM_DATA` = `3`
- `HTTP_CALL_RESPONSE_BODY` = `4`
- `GRPC_CALL_MESSAGE` = `5`
- `PLUGIN_CONFIGURATION` = `7`
- `FOREIGN_FUNCTION_ARGUMENTS` = `8`
- `UPSTREAM_CONFIGURATION` = `9`


#### `proxy_map_type_t`

- `HTTP_REQUEST_HEADERS` = `0`
- `HTTP_REQUEST_TRAILERS` = `1`
- `HTTP_RESPONSE_HEADERS` = `2`
- `HTTP_RESPONSE_TRAILERS` = `3`
- `GRPC_CALL_INITIAL_METADATA` = `4`
- `GRPC_CALL_TRAILING_METADATA` = `5`
- `HTTP_CALL_RESPONSE_HEADERS` = `6`
- `HTTP_CALL_RESPONSE_TRAILERS` = `7`
- `HTTP_UPSTREAM_RESPONSE_HEADERS` = `8`


#### `proxy_peer_type_t`

- `UNKNOWN` = `0`
- `LOCAL` = `1`
- `REMOTE` =`2`


#### `proxy_context_type_t`

- `HTTP` = `1`
- `GRPC` = `2`
- `TCP` = `3`


#### `proxy_stream_type_t`

- `HTTP_REQUEST` = `0`
- `HTTP_RESPONSE` = `1`
- `DOWNSTREAM` = `2`
- `UPSTREAM` = `3`


#### `proxy_metric_type_t`

- `COUNTER` = `0`
- `GAUGE` = `1`
- `HISTOGRAM` = `2`


#### `proxy_last_upstream_state_t`

- `OK` = `0`
- `FAILED` = `1`


#### `wasi_errno_t`

- `SUCCESS` = `0`
- `BADF` = `8`
- `FAULT` = `21`
- `INVAL` = `28`
- `NOTSUP` = `58`


#### `wasi_fd_id_t`

- `STDOUT` = `1`
- `STDERR` = `2`


#### `wasi_clock_id_t`

- `REALTIME` = `0`
- `MONOTONIC` = `1`


[integration]: #Integration
[memory management]: #Memory-management
[serialized]: #Serialization

[host features]: ./registries/HOST_FEATURES.md
[`HAS_CORE`]: ./registries/HOST_FEATURES.md
[`HAS_LOGGING`]: ./registries/HOST_FEATURES.md
[`HAS_HTTP_HEADERS`]: ./registries/HOST_FEATURES.md
[`HAS_HTTP_WITH_BODY`]: ./registries/HOST_FEATURES.md
[`HAS_HTTP_CALLOUTS_BUFFERED`]: ./registries/HOST_FEATURES.md
[`HAS_HTTP_CALLOUTS_STREAMING`]: ./registries/HOST_FEATURES.md
[`HAS_GRPC`]: ./registries/HOST_FEATURES.md
[`HAS_GRPC_CALLOUTS_BUFFERED`]: ./registries/HOST_FEATURES.md
[`HAS_GRPC_CALLOUTS_STREAMING`]: ./registries/HOST_FEATURES.md
[`HAS_TCP_FILTER`]: ./registries/HOST_FEATURES.md
[`HAS_TCP_WITH_PAYLOAD`]: ./registries/HOST_FEATURES.md
[`HAS_KEY_VALUE_STORES`]: ./registries/HOST_FEATURES.md
[`HAS_SHARED_QUEUES`]: ./registries/HOST_FEATURES.md
[`HAS_TIMERS`]: ./registries/HOST_FEATURES.md
[`HAS_METRICS`]: ./registries/HOST_FEATURES.md
[`HAS_PROPERTIES`]: ./registries/HOST_FEATURES.md
[`HAS_CUSTOM_FUNCTIONS`]: ./registries/HOST_FEATURES.md
[`HAS_WASI_PREVIEW1_CORE`]: ./registries/HOST_FEATURES.md

[`proxy_abi_version_0_x_x`]: #proxy_abi_version_0_x_x
[`_initialize`]: #_initialize
[`main`]: #main
[`_start`]: #_start
[`proxy_on_memory_allocate`]: #proxy_on_memory_allocate
[`malloc`]: #malloc
[`proxy_on_plugin_create`]: #proxy_on_plugin_create
[`proxy_on_plugin_shutdown`]: #proxy_on_plugin_shutdown
[`proxy_plugin_done`]: #proxy_plugin_done
[`proxy_on_context_create`]: #proxy_on_context_create
[`proxy_on_context_finalize`]: #proxy_on_context_finalize
[`proxy_log`]: #proxy_log
[`proxy_get_log_level`]: #proxy_get_log_level
[`proxy_get_current_time_nanoseconds`]: #proxy_get_current_time_nanoseconds
[`proxy_set_tick_period_milliseconds`]: #proxy_set_tick_period_milliseconds
[`proxy_on_tick`]: #proxy_on_tick
[`proxy_set_buffer_bytes`]: #proxy_set_buffer_bytes
[`proxy_get_buffer_bytes`]: #proxy_get_buffer_bytes
[`proxy_get_buffer_status`]: #proxy_get_buffer_status
[`proxy_get_header_map_size`]: #proxy_get_header_map_size
[`proxy_get_header_map_pairs`]: #proxy_get_header_map_pairs
[`proxy_set_header_map_pairs`]: #proxy_set_header_map_pairs
[`proxy_get_header_map_value`]: #proxy_get_header_map_value
[`proxy_set_header_map_value`]: #proxy_set_header_map_value
[`proxy_add_header_map_value`]: #proxy_add_header_map_value
[`proxy_continue_stream`]: #proxy_continue_stream
[`proxy_close_stream`]: #proxy_close_stream
[`proxy_on_new_connection`]: #proxy_on_new_connection
[`proxy_on_downstream_data`]: #proxy_on_downstream_data
[`proxy_on_downstream_connection_close`]: #proxy_on_downstream_connection_close
[`proxy_on_upstream_data`]: #proxy_on_upstream_data
[`proxy_on_upstream_connection_close`]: #proxy_on_upstream_connection_close
[`proxy_on_request_headers`]: #proxy_on_request_headers
[`proxy_on_request_body`]: #proxy_on_request_body
[`proxy_on_request_trailers`]: #proxy_on_request_trailers
[`proxy_on_response_headers`]: #proxy_on_response_headers
[`proxy_on_response_body`]: #proxy_on_response_body
[`proxy_on_response_trailers`]: #proxy_on_response_trailers
[`proxy_send_local_response`]: #proxy_send_local_response
[`proxy_http_call`]: #proxy_http_call
[`proxy_on_http_call_response`]: #proxy_on_http_call_response
[`proxy_grpc_call`]: #proxy_grpc_call
[`proxy_grpc_stream`]: #proxy_grpc_stream
[`proxy_grpc_send`]: #proxy_grpc_send
[`proxy_grpc_cancel`]: #proxy_grpc_cancel
[`proxy_grpc_close`]: #proxy_grpc_close
[`proxy_get_status`]: #proxy_get_status
[`proxy_on_grpc_receive_initial_metadata`]: #proxy_on_grpc_receive_initial_metadata
[`proxy_on_grpc_receive`]: #proxy_on_grpc_receive
[`proxy_on_grpc_receive_trailing_metadata`]: #proxy_on_grpc_receive_trailing_metadata
[`proxy_on_grpc_close`]: #proxy_on_grpc_close
[`proxy_open_kvstore`]: #proxy_open_kvstore
[`proxy_set_shared_data`]: #proxy_set_shared_data
[`proxy_get_shared_data`]: #proxy_get_shared_data
[`proxy_delete_kvstore`]: #proxy_delete_kvstore
[`proxy_open_shared_queue`]: #proxy_open_shared_queue
[`proxy_enqueue_shared_queue`]: #proxy_enqueue_shared_queue
[`proxy_dequeue_shared_queue`]: #proxy_dequeue_shared_queue
[`proxy_delete_shared_queue`]: #proxy_delete_shared_queue
[`proxy_on_queue_ready`]: #proxy_on_queue_ready
[`proxy_define_metric`]: #proxy_define_metric
[`proxy_record_metric`]: #proxy_record_metric
[`proxy_increment_metric`]: #proxy_increment_metric
[`proxy_get_metric`]: #proxy_get_metric
[`proxy_get_property`]: #proxy_get_property
[`proxy_set_property`]: #proxy_set_property
[`proxy_call_foreign_function`]: #proxy_call_foreign_function
[`proxy_on_foreign_function`]: #proxy_on_foreign_function
[`proxy_on_upstream_select`]: #proxy_on_upstream_select
[`proxy_on_next_upstream`]: #proxy_on_next_upstream
[`proxy_on_upstream_info`]: #proxy_on_upstream_info

[`wasi_snapshot_preview1.fd_write`]: #wasi_snapshot_preview1.fd_write
[`wasi_snapshot_preview1.clock_time_get`]: #wasi_snapshot_preview1.clock_time_get
[`wasi_snapshot_preview1.random_get`]: #wasi_snapshot_preview1.random_get
[`wasi_snapshot_preview1.environ_sizes_get`]: #wasi_snapshot_preview1.environ_sizes_get
[`wasi_snapshot_preview1.environ_get`]: #wasi_snapshot_preview1.environ_get
[`wasi_snapshot_preview1.args_sizes_get`]: #wasi_snapshot_preview1.args_sizes_get
[`wasi_snapshot_preview1.args_get`]: #wasi_snapshot_preview1.args_get
[`wasi_snapshot_preview1.proc_exit`]: #wasi_snapshot_preview1.proc_exit

[`proxy_log_level_t`]: #proxy_log_level_t
[`proxy_status_t`]: #proxy_status_t
[`proxy_action_t`]: #proxy_action_t
[`proxy_buffer_type_t`]: #proxy_buffer_type_t
[`proxy_map_type_t`]: #proxy_map_type_t
[`proxy_peer_type_t`]: #proxy_peer_type_t
[`proxy_stream_type_t`]: #proxy_stream_type_t
[`proxy_metric_type_t`]: #proxy_metric_type_t
[`proxy_last_upstream_state_t`]: #proxy_last_upstream_state

[`wasi_errno_t`]: #wasi_errno_t
[`wasi_fd_id_t`]: #wasi_fd_id_t
[`wasi_clock_id_t`]: #wasi_clock_id_t
