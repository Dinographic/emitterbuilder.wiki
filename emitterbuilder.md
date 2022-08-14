# emitterbuilder

## Properties:

- `.options`: emitterbuilder constructor options. [type: Object]
- `._events`: list of events [type: Object]

## Constructor: 
### Usage
```js
new emitterbuilder(options)
```
### Parameters
- `options` (optional emitterbuilder options) [type: object]
- `options.ignoreWarns` (ignore warnings, disabled by default) [type: boolean]

## Methods:

### on(name, fn) 
*event receiver/listener*

Parameters:
- `name`: emit name [type: string]
- `fn`: function executed when emitted [type: function]

### once(name, fn) 
*single-use event receiver/listener*

Parameters:
- `name`: emit name [type: string]
- `fn`: function executed when emitted [type: function]

### emit(name, data) 
*emitter*

Parameters:
- `name`: emit name [type: string]
- `data`: data you'd like to transfer to the receiver (optional) [type: any]

### removeListener(name, fn) 
*removes a specific receiver/listener you created*

Parameters:
- `name`: emit name [type: string]
- `fn`: function executed by the receiver you'd like to delete [type: function]

`⚠️ May not work properly ⚠️`

### removeAllListeners(name) 
*removes all listeners listening an emit name*

Parameters:
- `name`: emit name [type: string]

### removeONlisteners() 
*removes all `.on` listeners*

### removeONCElisteners() 
*removes all `.once` listeners*

### resetListeners()
*resets/removes every listeners*

`returns <Boolean>`

### resetONlisteners()
*resets/removes every `.on` listeners*

`returns <Boolean>`

### resetONCElisteners()
*resets/removes every `.once` listeners*

`returns <Boolean>`

### manager()
*for debug*

`returns <Object>`
