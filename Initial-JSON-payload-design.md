# Object
An array of object that will roughly look as follows: 

`[{ ` <br /> 
`  type: "cube",` <br /> 
` size: {x,y,z},` <br /> 
 ` position: {x,y,z},` <br /> 
`  ...` The bellow are optional <br /> 
 ` translucency: 0.5,` <br /> 
`  color: {r,g,b},` <br /> 
 ` texture: ""` <br /> 
`}]` <br /> 


# Environment
An object that defines the environment in which we will render the objects
`[{ ` <br /> 
`  fileName: "render.png", ` <br /> 
`  canvas: {x,y},` <br /> 
`  light : [{` <br /> 
`    position: {x,y,z},` <br /> 
`    angle: 90,` <br /> 
`    color: {r,g,b}` <br /> 
`  }]` <br /> 
`  camera: {` <br /> 
`    position: {x,y,z},` <br /> 
`    angle: 90` <br /> 
`  }` <br /> 
`}]` <br /> 