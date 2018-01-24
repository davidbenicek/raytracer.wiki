# Object
An array of object that will roughly look as follows: 

`[{` <br />
`  type: "cube",` <br />
`  size: {x,y,z},` <br />
`  point: {x,y,z},` <br />
`  ...` The bellow are optional <br /> 
`  color: {r,g,b},` <br />
`  material: ""` <br />
`}]` <br />

# Environment
An object that defines the environment in which we will render the objects

`{` <br />
`  fileName: "render.png",` <br />
`  scene_size: {x,y},` <br />
`  background: {r,g,b}, //0  to 1` <br />
`  light : [{` <br />
`    position: {x,y,z},` <br />
`    color: {r,g,b},` <br />
`    intensity: 1.0` <br />
`  }]` <br />
`  camera: {` <br />
`    position: {x,y,z},` <br />
`    lookAt: {x,y,z}` <br />
`  }` <br />
`}` <br />