# Class diagram
```
                        +------------------------+                     
        Client          |         Message        |              Server  
                        +------------------------+                      
                        | type (string)          |                       
                        | content (JSON)         |                      
                        +---------+--------------+                      
                                  |                                      
                                  | +                                  
                                  | |                                    
+-----------+                     | |                        +-----------+
|  Handler  <------+              | |                  +----->  Handler  |
+-----------+      |              | |                  |     +-----------+
               +---v--------+     | |       +----------v-+               
+-----------+  |            |     v |       |            |   +-----------+
|  Handler  <--> MessageHub +- - - - - - - -+ MessageHub <--->  Handler  |
+-----------+  |            |       |       |            |   +-----------+
               +---^--------+       |       +----------^-+               
+-----------+      |                |                  |     +-----------+
|  Handler  <------+                |                  +----->  Handler  |
+-----------+                       |                        +-----------+
                                    |                                    
                                    +                                     
```

# General

Both client and server use a MessageHub to send and receive messages. The MessageHub is the only public connection between client and server. This offers the possibility to exchange the frontend with any other frontend in the future. 

Communication happens asynchronously through Message objects. The server itself is stateless, it stores only the current session of the user. 

# MessageHub

The MessageHub is the interface of both the client and server. Handler can register themselves to be called by the MessageHub. 
If a message is received from the MessageHub, the message is passed to the according handler. On the client side, there can even be multiple handler for a message type. 

## Message

The passed message is a JSON object containing two fields, a _type_ and a _content_. The type is a string, that identifies the type of message, the content is an arbitrary JSON object. 
