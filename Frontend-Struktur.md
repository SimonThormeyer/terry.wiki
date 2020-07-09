# Verwendete Tools:

| Funktion | Tool & Framework | 
| --- | --- | 
| Container | Docker | 
| Docker-OS | node:12 | 
| Musical Content | Tone.js | 
| Visual Content | React.js & Three.js | 
| Package Manager | yarn |


## KeyDown Events

- **Space** starts/stops Looprecord
- **Number Keys** (1-9) mutes/unmuted Looper with id (1-9)

# Component Structure 
How Components share information from one to another:

## Global State

The way we decided to manage information that needs to be shared between components from now on    

[Wiki Global State](https://github.com/SimonThormeyer/beuthSoundGroup/wiki/Global-State)

------

**Parent to Child :** 
1. give the parent the value preferably in the constructor. If necessary in the state. 
`this.valueParentToChild="Value From Parent to Child";`
2. when creating the child give it as a prop the value.
3. you can access the value through `this.props.<valueNameAssignedByParent>`

**Child to Parent :**
1. create a value in the parents state that will get the data from the child
2. write a function in the parent that the child will call with the new data as argument.
`parentFunction=(data_from_child)=>{...}`
3. in that function set the state in the parent with the updated value.
`this.setState({ valueThatComesFromChild1:data_from_child});`
4. give the child this function as a prop.
5. create an event function in the child that is called every change. `childToParent(event) {...}`
don't forget to bind 'this' for the function in the constructor. 
`this.childToParent = this.childToParent.bind(this);`
6. let this function call the prop function from the parent and give the new value as argument.
7. call the event function when the input should be given to the parent.

**Child to Child :**
1. let the child move the data to the parent.
2. give the data from the parent to the child.
for the single steep look at the above description. 

# Menu Component (Class)
- menu.js in src/frontend/component/menu.js
- Menu consists of four svg-Icons 
- the click on an icon triggers two functions

- handleClick() => The state is changed by toggle active SVG icon

Buttons call respective music functions
1. play/pausebutton => playFunction()
2. random/pausebutton => randomFunction()
3. loop/stopbutton => loopFunction()
4. record/stopbutton => recordFunction()