# gRPC Swift

* Proposal: SSWG-NNNN
* Authors: [Daniel Alm (Timing)](https://github.com/MrMage), [George Barnett (Apple)](https://github.com/glbrntt), [Tim Burks (Google)](https://github.com/timburks), [Michael Rebello (Lyft)](https://github.com/rebello95)
* Sponsor(s): TBD
* Review Manager: TBD
* Status: **Implemented**
* Implementation: [grpc-swift](https://github.com/grpc/grpc-swift/tree/nio)
* Forum Threads: [Pitch](https://forums.swift.org/t/pitch-nio-based-grpc-swift/29396)

## Package Description

A gRPC client and server library with code generation.

|   |   |
|---|---|
| **Package Name** | `GRPC` |
| **Module Name** | `GRPC` |
| **Proposed Maturity Level** | [Sandbox](https://github.com/swift-server/sswg/blob/master/process/incubation.md#process-diagram) |
| **License** | [Apache 2](http://www.apache.org/licenses/LICENSE-2.0) |
| **Dependencies** |[SwiftNIO 2.8][nio], [SwiftNIO HTTP2 1.6][nio-h2], [SwiftNIO SSL 2.4][nio-ssl], [SwiftNIO Transport Services 1.1][nio-ts], [SwiftProtobuf 1.5][sw-protobuf], [SwiftLog 1.0][sw-log]|

## Introduction

gRPC Swift is a community backed implementation of the gRPC over HTTP/2 protocol
built on top of SwiftNIO. It includes a runtime, a code generator, an
extensive suite of tests and examples.

## Motivation

gRPC is an industry standard protocol and a fundamental building block for
microservices enabling interoperability with services written in other
languages. Many implementations wrap a [core C-library][grpc] which can lead to
memory safety issues and is difficult to debug. There are further rough edges
on iOS where clients have to deal with network connectivity changes (e.g. LTE 
to WiFi). Having a gRPC server and client implementation in Swift built on top of 
Swift NIO will help to eliminate or reduce each of these issues.

## Proposed solution

We will use [SwiftNIO][nio] to provide the network layer, [SwiftNIO
SSL][nio-ssl] for TLS, [SwiftNIO HTTP2][nio-h2] for HTTP/2, and
[SwiftProtobuf][sw-protobuf] will be used for message serialization. We will also
use [SwiftNIO Transport Services][nio-ts] to provide first-class support for
Apple Platforms.

The following tutorials are intended as an introduction and high level overview 
of gRPC Swift:

- [Hello World][hello-world]: a quick-start guide to create and call your first 
  gRPC service using Swift, and
- [Route Guide][route-guide]: a more in-depth tutorial covering service 
  definition, generation of client and server code, and using the gRPC Swift API
  to create a client and server.

## Detailed design

This sections assumes you have read the [Route Guide][route-guide] tutorial.

### Server

The Server's NIO pipeline follows:

* `NIOSSLHandler` (if TLS is being used)
* If HTTP/1 (i.e. [gRPC-Web][grpc-web]):
  * `HTTPServerPipelineHandler`
  * `WebCORSHandler` (gRPC Swift)
* Otherwise (i.e. HTTP/2, "standard" gRPC):
  * `NIOHTTP2Handler`
  * `HTTP2StreamMultiplexer`
  * `HTTP2ToHTTP1ServerCodec`
* `HTTP1ToRawGRPCServerCodec` (gRPC Swift): translates HTTP/1 types to gRPC 
  metadata and length-prefixed messages, it also handles request/response state
  and message buffering since messages may span multiple frames. It is "Raw" 
  since the messages are bytes (i.e. not deserialized Protobuf messages).
* `GRPCChannelHandler` (gRPC Swift): configures the pipeline on receiving the 
  request head by looking at the request URI and finding an appropriate service 
  provider. This handler is removed from the pipeline when the handler has 
  configured the rest of the pipeline.
* `GRPCCallHandler` (gRPC Swift): handles the delivery of requests and responses 
  to and from a user implemented call handler.

`GRPCCallHandler` has one class per RPC type:

* `UnaryCallHandler`,
* `ClientStreamingCallHandler`,
* `ServerStreamingCallHandler`,
* `BidirectionalStreamingCallHandler`

Users provide their service logic by implementing a generated protocol which 
conforms to `CallHandlerProvider`:

```swift
/// Provides `GRPCCallHandler` objects for the methods on a particular service name.
///
/// Implemented by the generated code.
public protocol CallHandlerProvider: class {
  /// The name of the service this object is providing methods for, including the package path.
  ///
  /// - Example: "io.grpc.Echo.EchoService"
  var serviceName: String { get }

  /// Determines, calls and returns the appropriate request handler (`GRPCCallHandler`), depending on the request's
  /// method. Returns nil for methods not handled by this service.
  func handleMethod(_ methodName: String, callHandlerContext: CallHandlerContext) -> GRPCCallHandler?
}
```

Functions on the generated protocol (the service provider protocol) correspond to 
RPCs in the service definition. A default implementation of 
`handleMethod(_:callHandlerContext:)` on the generated protocol maps the method name
to an appropriate `GRPCCallHandler` (based on the call type) and method implementation 
(provided by the user) and calls it with the necessary context.

The service provider implementation is provider to the server as part of its 
configuration:

```swift
let configuration = Server.Configuration(
  // Host and port to bind to.
  target: .hostAndPort("localhost", 0),
  // EventLoopGroup to run on.
  eventLoopGroup: eventLoopGroup,
  // Array of CallHandlerProviders, i.e. the services to offer.
  serviceProviders: [ServiceProviderImpl()]
  // An error delegate.
  errorDelegate: nil,
  // TLS configuration, a subset of NIO's TLSConfiguration.
  tls: nil
)

let server: EventLoopFuture<Server> = Server.start(configuration: configuration)
```

The configuration (`Server.Configuration`) includes what the server should bind
to (host and port, Unix domain socket), the event loop group it use, TLS
configuration (optional), error delegate (optional) and a list of
`CallHandlerProvider`s which it may use to serve requests.

#### Overview of Server Types

- `Server`: for starting a Server.
- `CallHandlerProvider`: protocol to which generated service protocols conform,
  users implement methods on the generated protocol to provide their service logic.
- `StatusOnlyCallContext`: context provided to unary RPCs.
- `StreamingResponseCallContext`: context provided to server streaming and
  bidirectional streaming RPCs.
- `UnaryResponseCallContext`: context provided to client streaming RPCs.
- `BaseCallHandler`: NIO channel handler from which other channel handlers for 
  different RPC types are derived.

### Client

The client's channel pipeline follows:

* `NIOSSLHandler` (if TLS is being used)
* `NIOHTTP2Handler`
* `HTTP2StreamMultiplexer`

Each call is made on an HTTP/2 stream channel whose pipeline is:

* `HTTP2ToHTTP1ClientCodec`
* `HTTP1ToRawGRPCClientCodec` (gRPC Swift): translates HTTP/1 types into gRPC metadata and
  length-prefixed messages, it also handles request/response state and message buffering
  since messages may span multiple frames. It is "Raw" since the emitted messages are just
  bytes and not serialized Protobuf messages.
* `GRPCClientCodec` (gRPC Swift): handles encoding/decoding of messages.
* `ClientRequestChannelHandler` (gRPC Swift): handles sending messages from the client, has
  unary and streaming versions.
* `ClientResponseChannelHandler` (gRPC Swift): handles receiving messages from the server,
  has unary and streaming versions. Holds the promises for the varying futures
  exposed in the `ClientCall` protocols. It also holds the logic for timing out
  calls and handling errors.

Note that other handlers exist in the pipeline for error handling and verification 
(i.e. TLS handshake was successful and a valid protocol was negotiated) but were
omitted for brevity.

The differences between the four call types are just in their construction and 
request and response handlers.

#### Making Calls

The user makes RPC calls using a generated client and receives a `ClientCall`:

```swift
public protocol ClientCall {
  associatedtype RequestMessage: Message
  associatedtype ResponseMessage: Message

  /// Initial response metadata.
  var initialMetadata: EventLoopFuture<HTTPHeaders> { get }

  /// Status of this call which may be populated by the server or client.
  var status: EventLoopFuture<GRPCStatus> { get }

  /// Trailing response metadata.
  var trailingMetadata: EventLoopFuture<HTTPHeaders> { get }

  /// Cancel the current call.
  func cancel()
}
```

The calls which have a single response from the server (unary and client
streaming) implement `UnaryResponseClientCall` which extends `ClientCall` to
include a future response:

```swift
public protocol UnaryResponseClientCall: ClientCall {
  /// The response message returned from the service if the call is successful.
  /// This may be failed if the call encounters an error.
  var response: EventLoopFuture<ResponseMessage> { get }
}
```

For calls which have any number of responses from the server (server streaming
and bidirectional streaming), constructing the call requires a response handler:
`(ResponseMessage) -> Void`.

Calls sending a single request to the server (unary and server streaming) accept
a single request on initialization. Calls which send any number of requests to
the server (client streaming and bidirectional streaming) return a call which
conforms to `StreamingRequestClientCall` which extends `ClientCall` to provide
methods for sending messages to the server:

```swift
public protocol StreamingRequestClientCall: ClientCall {
  /// Sends a message to the service.
  func sendMessage(_ message: RequestMessage) -> EventLoopFuture<Void>
  func sendMessage(_ message: RequestMessage, promise: EventLoopPromise<Void>?)

  /// Sends a sequence of messages to the service.
  func sendMessages<S: Sequence>(_ messages: S) -> EventLoopFuture<Void> where S.Element == RequestMessage
  func sendMessages<S: Sequence>(_ messages: S, promise: EventLoopPromise<Void>?) where S.Element == RequestMessage

  /// Terminates a stream of messages sent to the service.
  func sendEnd() -> EventLoopFuture<Void>
  func sendEnd(promise: EventLoopPromise<Void>?)
}
```

Each of the four call types can be made from factory methods on the `GRPCClient` protocol.
Their call signatures are:

```swift
public func makeUnaryCall<Request: Message, Response: Message>(
  path: String,
  request: Request,
  callOptions: CallOptions? = nil,
  responseType: Response.Type = Response.self
) -> UnaryCall<Request, Response>

public func makeServerStreamingCall<Request: Message, Response: Message>(
  path: String,
  request: Request,
  callOptions: CallOptions? = nil,
  responseType: Response.Type = Response.self,
  handler: @escaping (Response) -> Void
) -> ServerStreamingCall<Request, Response>

public func makeClientStreamingCall<Request: Message, Response: Message>(
  path: String,
  callOptions: CallOptions? = nil,
  requestType: Request.Type = Request.self,
  responseType: Response.Type = Response.self
) -> ClientStreamingCall<Request, Response>

public func makeBidirectionalStreamingCall<Request: Message, Response: Message>(
  path: String,
  callOptions: CallOptions? = nil,
  requestType: Request.Type = Request.self,
  responseType: Response.Type = Response.self,
  handler: @escaping (Response) -> Void
) -> BidirectionalStreamingCall<Request, Response>
```

This keeps the code generation straightforward: the generated client stubs call
these functions with some static information, such as the path (e.g.
`"/routeguide.RouteGuide/GetFeature"`) and the appropriate request and response types.

In cases where no client has been generated, an `AnyServiceClient` can be used.
It provides the above methods but has no stubs for a service:

```swift
let anyServiceClient: AnyServiceClient = ...

// Equivalent to: routeGuide.getFeature(...)
let getFeature = anyServiceClient.makeUnaryCall(
  path: "/routeguide.RouteGuide/GetFeature",
  request: Routeguide_Point.with { 
    // ... 
  },
  responseType: Routeguide_Feature.self
)
```

#### Making Clients

A client requires a connection to a gRPC server, this is done via `ClientConnection`
which, like the server, is initialized with some configuration:

```swift
let configuration = ClientConnection.Configuration(
  target: .hostAndPort("localhost", "8080"),
  eventLoopGroup: group,
  // Delegates for observing errors and connectivity state changes:
  errorDelegate: nil,
  connectivityStateDelegate: nil,
  // TLS configuration, a subset of NIO's TLSConfiguration:
  tls: nil,
  // Connection backoff configuration:
  connectionBackoff: ConnectionBackoff()
)

let connection = ClientConnection(configuration: configuration)
```

Clients take a `ClientConnection` and an optional `CallOptions` struct on
initialization:

```swift
// Call options used for each call unless specified at call time.
// Has support for custom metadata (headers) and call timeouts amongst a few
// other things.
let defaultCallOptions = CallOptions(timeout: .seconds(rounding: 90))

// Create a client, this would usually be generated from a proto.
let routeGuide = Routeguide_RouteGuideServiceClient(
  connection: connection,
  defaultCallOptions: defaultCallOptions  // optional
)
```

##### Connection lifecycle

During initialization the NIO `Channel` for the connection is created and stored
in an `EventLoopFuture`. The connection is created using the exponential
[backoff algorithm described by gRPC][grpc-backoff]. The state of the connection
is monitored (using the states defined by gRPC: idle, connecting, ready,
transient failure, and shutdown) and will automatically reconnect (with backoff)
if the channel is closed but the close was not initiated by the user.

Users may optionally provide a connectivity state delegate to observe these
changes:

```swift
public protocol ConnectivityStateDelegate {
  func connectivityStateDidChange(from oldState: ConnectivityState, to newState: ConnectivityState)
}
```

#### Overview of Client Types

- `ClientConnection`: manages the connection to a gRPC server.
- `GRPCClient` and `GRPCServiceClient`: protocols to which clients conform, 
  providing factory methods for initiating RPCs.
- `ClientCall`: base protocol which all RPC call types conform to.
- `StreamingRequestClientCall` extension of `ClientCall` for RPCs which have
  client streaming (client-streaming and bidirectional streaming).
- `UnaryResponseClientCall` extension of `ClientCall` for RPCs which have
  unary respones (unary and client-streaming).

### Apple Platform Support

The library also provides a means to run using NIO Transport Services instead
where it’s supported on Apple platforms. The user only has to provide a
correctly typed `EventLoopGroup` in their `Configuration` and gRPC Swift will 
pick the appropriate bootstrap. To aid this we provide some utility functions:

```swift
public enum NetworkPreference {
  // NIOTS when available, NIO otherwise
  case best
  // Pick manually
  case userDefined(NetworkImplementation).
}

public enum NetworkImplementation {
  // i.e. NIOTS (this has the appropriate @available/#if canImport(Network))
  case networkFramework
  // i.e. NIO
  case posix
}

public enum PlatformSupport {
  // Returns an EventLoopGroup of the appropriate type based on user preference.
  public static func makeEventLoopGroup(
    loopCount: Int,
    networkPreference: NetworkPreference = .best
  ) -> EventLoopGroup {
    // ...
  }
}
```

One thing to note with the NIO Transport Services support is that TLS is always
provided by [SwiftNIO SSL][nio-ssl], even when [Network.framework][nw-framework] 
is being used. Ideally we would provide TLS via [Network.framework][nw-framework] 
if it’s being used, however abstracting over the different configuration for the 
two interfaces is not trivial.

### Possible Areas of Improvement

* Much of the configuration in the gRPC core library is via
  ["channel arguments"][grpc-chan-args]. Some of these options are surfaced via
  `Configuration` and `CallOptions`, however, providing a mechanism where new
  options can be added without breaking API (i.e. adding an additional field to
  a struct) would be beneficial.
* Removing the HTTP1 code from the client pipeline may yield a small performance
  improvement.
* The server cannot be configured to choose the level of support for gRPC Web
  (that is: gRPC Web is always supported), making this configurable would be
  better for users who only want to support standard gRPC.
* When using NIO Transport Services on Apple Platforms, TLS is always provided
  via NIO's `NIOSSLHandler` and not via [Network.framework][nw-framework].

## Maturity Justification

gRPC Swift has approximately 300 tests including the [gRPC Interoperability Test
Suite][grpc-interop] and has CI on macOS and Ubuntu 18.04, each running Swift 5.0 
and Swift 5.1. In CI the interoperability test suite is run against the gRPC C++ 
interoperability test server.

However, there is not enough production use or a large enough number of 
contributors to justify incubation.

## Alternatives considered

Wrapping the core gRPC library and providing bindings in Swift (the current
gRPC Swift approach) has the issues set out in the Introduction. This approach
is also not aligned with the SSWG minimal requirements since it wraps C instead
of providing a native approach.

[echo-example]: https://github.com/grpc/grpc-swift/tree/nio/Sources/Examples/Echo.
[grpc-backoff]: https://github.com/grpc/grpc/blob/master/doc/connection-backoff.md
[grpc-chan-args]: https://grpc.github.io/grpc/cpp/group__grpc__arg__keys.html
[grpc-io]: https://grpc.io
[grpc-web]: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
[grpc]: https://github.com/grpc/grpc
[grpc-interop]: https://github.com/grpc/grpc/blob/master/doc/interop-test-descriptions.md
[nio-h2]: https://github.com/apple/swift-nio-http2
[nio-ssl]: https://github.com/apple/swift-nio-ssl
[nio-ts]: https://github.com/apple/swift-nio-transport-services
[nio]: https://github.com/apple/swift-nio
[nw-framework]: https://developer.apple.com/documentation/network
[protobuf]: https://github.com/protocolbuffers/protobuf
[sw-log]: https://github.com/apple/swift-log
[sw-protobuf]: https://github.com/apple/swift-protobuf
[hello-world]: https://github.com/grpc/grpc-swift/blob/nio/docs/quick-start.md
[route-guide]: https://github.com/grpc/grpc-swift/blob/nio/docs/basic-tutorial.md
[route-guide-get]: https://github.com/grpc/grpc-swift/blob/0df475fe2e70cbc998f0841b22305030438ec6e9/Sources/Examples/RouteGuide/Server/RouteGuideProvider.swift#L36
[route-guide-list]: https://github.com/grpc/grpc-swift/blob/0df475fe2e70cbc998f0841b22305030438ec6e9/Sources/Examples/RouteGuide/Server/RouteGuideProvider.swift#L48