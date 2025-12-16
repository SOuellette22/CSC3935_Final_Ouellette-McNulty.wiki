# Description of Protocol

The Real‑Time Streaming Protocol (RTSP) is an application‑layer network protocol designed to control the delivery of multimedia streams such as audio and video. RTSP works much like a “remote control” for streaming servers where clients send text‑based commands like play, pause, record, and teardown to manage sessions with the server. This protocol is session‑oriented: when a client sets up a stream, the server issues a Session ID that must be included in all subsequent requests. 

## TCP and Why

We chose TCP since the RTSP Protocol uses TCP as its transport protocol. The other time TCP was used was during the transmission of data for the songs we decided on, since we already had the infrastructure needed to implement it, which made it much easier to add those features.

## Message Types

Common headers that appear across the different messages include CSeq (command sequence number), Session (session identifier), Transport (negotiation details), and Range (time intervals).
### Options
 - This method allows a client to see the different method types that the server they are wishing to connect to has.
 - Lets the client ask the server which methods it supports. The CSeq field tracks the request number, and the server responds with a Public header  listing available methods.
 - Example of how the messages are structured;
   ```
   C -> S
   Options * RTSP/1.0
   CSeq: x

   ------------------------------

   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   Public: <list_of_methods>
   ```

### Describe
 - This allows a client to show all the contents that are on a given server.
 - Requests a description of the media available on the server. Fields include CSeq (sequence number), Accept (the content type the client can handle, e.g. application/sdp), and the server responds with Content-Type, Content-Length, and the actual description body.
 - Example of how the messages are structured:
   ```
   C -> S
   DESCRIBE rtsp://server/media RTSP/1.0
   CSeq: x
   Accept: application/sdp

   ------------------------------
   S -> C
   RSTP/1.0 200 OK
   CSeq: x
   Content-Type: application/sdp
   Content-Length: nnn
   <SDP_body>
   ```

### Setup
 - This allows a client to set up a transport mechanism to be used for streaming media. During this message, the server uses a unique session ID and every message that is in the same session following the setup message will require the use of the session ID.
 - Establishes the transport mechanism for streaming. Fields include CSeq, Transport (parameters like protocol and ports), and the server responds with a Session ID that must be used in all subsequent requests.
 - Example of how the messages are structured:
   ```
   C -> S
   SETUP rtsp://server/media RTSP/1.0
   CSeq: x
   Transport: <transport_parameters>

   ------------------------------
   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   Session: <session_id>
   Transport: <transport-parameters>
   ```

### Play
 - This allows a client to play media from the given server.
 - Starts playback of the requested media. Requires CSeq and Session to identify the stream, and may include a Range header to specify start and end times. The server can respond with RTP-Info to synchronize playback.
 - Example of how the messages are structured:
   ```
   C -> S
   PLAY rtsp://server/media RTSP/1.0
   CSeq: x
   Session: <session_id>
   Range: <start>-<end> (optional)

   ------------------------------
   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   Session: <session_id>
   RTP-Info: <sync_info> (optional)

### Pause
 - This allows a client to pause media from being played from the given server.
 - Temporarily halts playback. Must include CSeq and Session so the server knows which stream to pause.
 - Example of how the messages are structured:
   ```
   C -> S
   PAUSE rtsp://server/media RTSP/1.0
   CSeq: x
   Session: <session_id>

   ------------------------------
   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   Session: <session_id>
   ```

### Record
 - This allows a client actually to upload the media to the server.
 - Begins recording or uploading media to the server. Uses CSeq and Session to identify the session, and may include a Range header to indicate the recording time window.
 - Example of how the messages are structured:
   ```
   C -> S
   RECORD rtsp://server/media RTSP/1.0
   CSeq: x
   Session: <session_id>
   Range: clock=20250101T120000Z
   
   ------------------------------
   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   Session: <session_id>
   ```

### Data
- This allows the client and server to send data back and forth to each other.
- This is used during the recording and playing of music from the client to the server and from the server to the client, respectively. The header section is either DATA or END, depending on whether it contains data or marks the end of the stream.
   ```
   C -> S
   DATA <header> RSTP/1.0
   CSeq: x
   Session: <session_id>
   
   ------------------------------
   S -> C
   DATA <header> RSTP/1.0
   CSeq: x
   Session: <session_id>
   ```

### Teardown
 - This allows a client to tear down a session with the given server.
 - Ends the session and frees server resources. Requires CSeq and Session to ensure the correct session is terminated, with the server confirming via 200 OK.
 - Example of how the messages are structured:
   ```
   C -> S
   TEARDOWN rtsp://server/media RTSP/1.0
   CSeq: x
   Session: <session_id>

   ------------------------------
   S -> C
   RTSP/1.0 200 OK
   CSeq: x
   ```

## Protocol Diagrams

### Example of Options, Description, and Teardown Messages
```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Connection Establishment
    Client->>Server: OPTIONS
    Server->>Client: 200 OK (Supported methods)

    Note over Client,Server: Session Description
    Client->>Server: DESCRIBE
    Server->>Client: 200 OK (Media description)

    Note over Client,Server: Session Termination
    Client->>Server: TEARDOWN
    Server->>Client: 200 OK
```

### Playing Music
```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Session Setup
    Client->>Server: SETUP
    Server->>Client: 200 OK (Session ID, transport info)

    Note over Client,Server: Playback
    Client->>Server: PLAY
    Server->>Client: 200 OK
    loop During Playback
        Server->>Client: DATA Messages (media stream)
    end

    Note over Client,Server: Pause Playback
    Client->>Server: PAUSE
    Server->>Client: 200 OK

    Note over Client,Server: Resume Playback
    Client->>Server: PLAY
    Server->>Client: 200 OK
    loop During Playback
        Server->>Client: DATA Messages (media stream)
    end
    Server->>Client: END Messages

    Note over Client,Server: Session Termination
    Client->>Server: TEARDOWN
    Server->>Client: 200 OK
```

### Record Music onto Server

```mermaid
   sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Session Setup
    Client->>Server: SETUP
    Server->>Client: 200 OK (Session ID, transport info)

    Note over Client,Server: Recording
    Client->>Server: RECORD
    Server->>Client: 200 OK
    loop During Recording
        Client->>Server: DATA Messages (media upload)
    end
    Client->>Server: END Messages

    Note over Client,Server: Session Termination
    Client->>Server: TEARDOWN
    Server->>Client: 200 OK
```
