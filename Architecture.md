# Kaleidoscope architecture

```mermaid
graph LR
 WebCam[WebCam picture] --> Mesh[Mesh calculation]
 Mesh --> VertexShader[Vertex shader]
 VertexShader --> FragmentShader[Fragment shader]
 FragmentShader --> Camera[3D camera]
```