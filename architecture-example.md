```mermaid

```

Parigot is a system based entirely Remote Procedure Calls (RPCs).  This quickly begs the question of how does one interact
with existing services that were not designed to work with parigot? Answering this question requires one to define the 
notion of the _inside_ and the _outside_ of a parigot deployment.

For this diagram, let's assume that we want to integrate with an external Redis server.

```mermaid
%%{init: { "sequence": { "wrap": true} }}%%
sequenceDiagram
participant my_program
participant Edge_Translator
participant Redis_Server

rect rgb(200, 150, 255)
my_program-XEdge_Translator: [Parigot RPC] Set(someKey,someValue)
end
rect rgb(191, 223, 255)
Edge_Translator->>Redis_Server: [Redis protocol] Set(someKey,someValue)
end
```

The notation with X at the end of the arrow means that the protocol used is parigot's internal RPC protocol.  (The
particulars of this parigot protocol are discussed elsewhere, but, basically, you can think of it as a sequence of UDP
packets.) The notation without an X here means the standard Redis protocol.

A few key things to note about this seemingly simple diagram:
* The section in purple above would be considered an "inside" interaction because it is communication _between_ two
parigot services (my_program and Edge_Translator).
* The section in light blue above would be considered an "outside" interaction because it is communication between
the services (or "programs" or "servers" or whatever) Edge_Translator and Redis_Server and these are outside the domain
of parigot.
* The Edge_Translator is _both_ inside and outside of parigot&mdash;it is on the "edge".
* Although it is described as "outside" from the standpoint of parigot and indeed my_program, it is highly unlikely
that a Redis server would be deployed in a way that would expose it to the public internet.  It would still be 
"inside" the security boundary of the application or organization using it.

## Writing an Edge Translator

The process of writing an Edge Translator follows directly from the diagram above.  On one "side" you speak the
parigot protocol and on the other "side" the Redis protocol.  Here is a _very_ simplified example of how this might
work, starting with the protobuf definitions of the data and function calls on the parigot side.

`pb/redis.proto` (the data description)
```proto3

message KeySetRequest {
  string key = 1;
  string value = 2;
  int64 duration = 3;
}

message StatusCommand {
  string name =1;
  string full_name = 2;
  string result = 3;
  string err = 4;
}

message KeyGetRequest {
  string key = 1;
}
```

`redis.proto` (the function description)
```proto3

service Rdb {
  rpc Set(pb.SetKeyRequest) returns (pb.StatusCommand);
  rpc Get(pb.GetKeyRequest) returns (pb.StatusCommand);
}
```

For clarity, we have omitted parts of the protocol buffers definitions.

### Organization of the code
With the `.proto` files defined, the code generator from parigot will create boilerplate
code so that it is possible to easily write the logic to convert the protocols.
Again, this is somewhat simplified version of code and it assumes you are using the [go-redis](https://redis.uptrace.dev/guide/#clients) to interface to the Redis server.

`server.proto` (the parigot server and the Redis client)
```go

func main() {
	redis.Run(&myRedisServer{})
}

type myRedisServer struct{
  client *redis.Client
}

func (m *myRedisServer) Ready() bool {
        // tell parigot what types you implement
	if _, err := lib.Export1("redis", "Rdb"); err != nil {
		print("ready: error in attempt to export redis.Rdb: ", err.Error(), "\n")
		return false
	}
        // connect to the redis server so we have the client in hand
        m.client = redis.NewClient(&redis.Options{
	  Addr:	  "redishost:6379",
	  Password: "", // no password set
	  DB: 0,  // use default DB
        })
        // start the server code running
	if _, err := lib.Run(false); err != nil {
		print("ready: error in attempt to signal Run: ", err.Error(), "\n")
		return false
	}
	return true
}

func (m *myRedisServer) Set(pctx lib.Pctx, inProto proto.Message) error {
	req := inProto.(*pb.KeySetRequest) // xxx this needs to be fixed, this should be the type of inProto
        st:=m.client.Set(context.Background(), req.Key, req.Value, req.Duration)
        // should check for error here by looking at the statusCommand returned (st)
	return nil
}

func (m *myRedisServer) Get(pctx lib.Pctx, inProto proto.Message) error {
	req := inProto.(*pb.KeyGetRequest) // xxx this needs to be fixed, this should be the type of inProto
        st:=m.client.Set(context.Background(), req.Key)
        // should check for error here by looking at the statusCommand returned (st)
	return nil // really should use the StatusCommand st and Result() method
}

```

This example, although simplified, should make it clear what is necessary to build the Edge Translation.  In summary,
use the parigot machinery for code generation to implement the "redis service" in terms of the redis client created 
in `Ready()`.

When this server is used from "inside" the parigot "world" the parigot programmer, such as in my_program above, the
Edge Translator _is_ a redis service.

## Other Edge Translators

### HTTP

For the purpose of explanation, let's briefly see how a couple of other Edge Translators would work:
```mermaid
%%{init: { "sequence": { "wrap": true} }}%%
sequenceDiagram
participant my_program
participant Edge_Translator
participant web_browser

rect rgb(200, 150, 255)
web_browser->>Edge_Translator: [HTTP 1/2] POST /foo/bar?fleazil=quux
end
rect rgb(191, 223, 255)
Edge_Translator-Xmy_program: [Parigot protocol] Post(/foo/bar,map[string]string{fleazil:quux})
end
```

In this case, the flow of control works the other way with the web browser initiating a call to the parigot program.
Again, however, the fact that the request is actually HTTP is "papered over" by sending the parameters necessary to
my_program so that it thinks of this as a normal RPC request.  It is also important to note that in a real deployment
the Edge_Translator would actually be visible to the public internet, unlike the Edge Translator in the Redis example.

Since the protocol used by Parigot for its internal communications (with the X on the line in the diagrams above) 
is the same as the one that HTTP 3 is built on, it is likely, but is not yet confirmed, that it no translation
or minimal translation will be necessary to have a browser speak HTTP 3 with a parigot program.  Currently, 
most major browsers support HTTP 3 although it may require a user to enable it in settings.  It is estimated that 
about 7% of the world's HTTP traffic is already using HTTP 3.

## Automatic Generation (Open API or similar)

The calls made by clients (web browsers) to an Open API based service would work identically to the diagram above, 
with one exception.  Because  Open API is defined as a grammar or "specification" rather than by some existing protocol, 
as Redis is, it would be quite easy to build a generator that can take _any_ Open API-based yaml file and generate 
the Edge Translator and `.proto` files that are necessary.  This would mean that any changes to the open api yaml file would be immediately reflected in the code needed to make it "appear" that the remote web browser is speaking the 
parigot protocol.

## A word of warning (databases)

Parigot requests that originate at "clients", broadly defined, are expected to return quickly, perhaps in less than
500 milliseconds.  This requirement has been put in place to insure that users get excellent interactive performance
and never experience their web browser just "hanging" will the server does some processing.  

The implication of this rule is that _all_ requests should not block and should instead return a token that represents
the in progress computation.  If one were writing a Edge Translator for a relational database&mdash;where queries may
take much longer than 500 milliseconds&mdash;then the translator should return a token to the caller that the caller
can then hand back to the Edge Translator later to see if the query is completed and if so what the error or query result
was.

It is expected that the "token" handed back by the Edge Translator to a relational database will actually be of the type
`lib.Id`.  In a web application, this Id (usually displayed as `[q-062AF9]` or similar) should be handed all the way back to the client and the client should then use that token to repeatedly query the server about the status of the query or
to cancel the query as it is no longer desired.  Why? This strategy allows the client to remain in control of the entire
process, including allowing a user to "stop waiting".  If the client program receives such a token, it can easily put
up dialog box that says "doing your computation, click here to abort" and then periodically poll.

A client program running in browser that supports HTTP 3 could also be implemented to request a notification from the
server (an RPC call from server to client using the parigot protocol) rather that polling.

### Two minor helpers

The requirement that a request returns in 500 milliseconds may seem quite draconian.  Two parts of a parigot
service make that much easier to manage:
* Periodically, parigot will call a special function on the server called "Cleanup".  This guaranteed to never be
less than 60 seconds from the previous call to Cleanup() and not more than 10 minutes since the previous call.  This
call allows a server to create these "tokens" that are passed to clients without concern about leaking resources.
The Cleanup() function, combined with some bookkeeping, can remove old, no longer needed tokens and the associated
resources.
* Parigot offers an API for running longer computations in the background via the function Worker(). Obviously, calls
to Worker() are not going to be originating with some client web browser but rather from parigot itself.  For free
customers, it is expected that the time limit on the these Worker() calls will be 90 seconds.
