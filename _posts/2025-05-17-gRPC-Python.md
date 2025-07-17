---
title: "gRPC Python"
date: 2025-05-17
---
Getting into gRPC for the first time? Well here is a little guide for you.

#### Packages needed
- grpc-tools

#### File structure
```
├── Dockerfile
├── client.py
├── myitems.proto
├── requirements.txt
└── server.py
```

### Proto file
To start out we have a proto file that we are going to define a proto file declaring four RPC methods
- Unary: GetItemById(ItemRequest) returns (ItemResponse)
- Server‐Streaming: ListAllItems(Empty) returns (stream ItemResponse)
- Client‐Streaming: AddItems(stream ItemRequest) returns (ItemsAddedResult)
- Bidirectional: ChatAboutItems(stream ChatMessage) returns (stream ChatMessage)

I have named my proto file *myitems.proto* but you can name it however you want as long as you keep the .proto extension. 

Here is the code snippet 

    syntax = "proto3";
    package myitems;

    message ItemRequest {
    int32 id = 1;
    }

    message ItemName {
    string name = 1;
    }

    message ItemResponse {
    int32 id = 1;
    string name = 2;
    }

    message ItemsCount {
    int32 total_count = 1;
    }

    message ChatMessage {
    string content = 1;
    }

    message Empty {}

    service ItemService {
    rpc GetItemById(ItemRequest) returns (ItemResponse);
    rpc ListAllItems(Empty) returns (stream ItemResponse);
    rpc AddItems(stream ItemName) returns (ItemsCount);
    rpc EditItemById(ItemRequest) returns (ItemResponse);
    rpc DeleteItemById(ItemRequest) returns (ItemsCount);
    rpc ChatAboutItems(stream ChatMessage) returns (stream ChatMessage);
    }


You then need to compile your proto file. This can be done using a ready‐made Docker image for protoc. However, these are a bit harder to find for python so we will just install the relevant packages and then do the compilation on the command shell. 

    python3 -m grpc_tools.protoc --proto_path=. myitems.proto --python_out=. --grpc_python_out=.

You should now have myitems_pb2.py and myitems_pb2_grpc.py in your local directory, contain‐
ing the Python classes for your messages and service stubs

### Implement the gRPC Server

Create server.py, and implement the server code. This is a sample of sample code you can use in the sample file. This sample implements the following function:

- Unary (GetItemById): find a matching item, return as ItemResponse. Use gRPC status codes
(e.g. NOT_FOUND) if the item does not exist.
- Server‐streaming (ListAllItems): loop over all items, yield an ItemResponse for each.
-  Client‐streaming (AddItems): read multiple ItemRequest messages, append them to items,
then return an ItemsAddedResult with a final count.
-  Bidirectional (ChatAboutItems): read each ChatMessage from the client, respond with a ChatMessage.


    import grpc
    from concurrent import futures
    import myitems_pb2 as pb2
    import myitems_pb2_grpc as pb2_grpc

    items = [
        {"id": 1, "name": "First"},
        {"id": 2, "name": "Second"}
    ]

    class ItemServiceServicer(pb2_grpc.ItemServiceServicer):
        def GetItemById(self, request, context):   
            for item in items:
                if item["id"] == request.id: 
                return pb2.ItemResponse(id=item["id"], name = item["name"])
            context.set_code(grpc.StatusCode.NOT_FOUND)
            context.set_details(f"Item with id {request.id} not found")
            return pb2_grpc.ItemResponse()

        def ListAllItems(self, request, context):
        for item in items: 
            yield pb2.ItemResponse(id=item["id"], name = item["name"])


        def AddItems(self, request_iterator, context): 
            count = len(items)
            if len(items)> 0 :
                last_id = items[-1]['id'] 
            else:
                last_id = 0
            for item in request_iterator:
                new_item =  { 'id': last_id+1, 'name': item.name}
                items.append(new_item)
                last_id += 1
                count += 1
            return pb2.ItemsCount(total_count = count)

        def ChatAboutItems(self, request_iterator, context):
            for message in request_iterator:
            reply= f"Your message was: { message.content}"
            yield pb2.ChatMessage(content=reply)

    def serve():
        server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
        pb2_grpc.add_ItemServiceServicer_to_server(
            ItemServiceServicer(),
            server
        )
        server.add_insecure_port('[::]:50051')
        server.start()
        server.wait_for_termination()

    if __name__ == '__main__':
    serve()

You can now proceed to Dockerize the server 

#### Dockerize the gRPC Server

Create a Docker file in your directory and paste the following code

    FROM python:3.9-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    COPY . .
    EXPOSE 50051
    CMD ["python", "server.py"]


Build and run the Docker container

    docker build -t myitems-grpc:1.0 .
    docker run -d -p 50051:50051 myitems-grpc:1.0


####  Write a Python gRPC Client

Create a client.py file in your directory. In client.py, import your stubs and connect to localhost:50051. Test each RPC pattern


You can run python client.py locally to verify your gRPC container is responding properly.


#### Testing