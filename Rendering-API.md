This page proposes the structure and most important parts of the rendering API.

## Design goals
The API must meet the following requirements:

- It must represent a communication towards a rendering endpoint, therefore abstractions are highly advised to cope with serialization and marshalling.
- Must be able to instruct a rendering endpoint to create a scene.
- Must be able to send a rendering point messages to specify the occurrence of an event in the scene.
- Should be asynchronous.