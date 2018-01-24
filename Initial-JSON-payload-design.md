# Object
An array of object that will roughly look as follows: 

`[{ ` <br /> 
`  type: "cube",` <br /> 
` size: {x,y,z},` <br /> 
 ` position: {x,y,z},` <br /> 
`  ...` <br /> 
 ` translucency: 0.5,` <br /> 
`  color: {r,g,b},` <br /> 
 ` texture: ""` <br /> 
`}]` <br /> 


# Environment
An object that defines the environment in which we will render the objects
[{
  fileName: "render.png",
  canvas: {x,y},
  light : [{
    position: {x,y,z},
    angle: 90,
    color: {r,g,b}
  }]
  camera: {
    position: {x,y,z},
    angle: 90
  }
}]