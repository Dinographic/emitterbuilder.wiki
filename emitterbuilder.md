# emitterbuilder

## Properties

- `.options`: emitterbuilder constructor options. [type: Object]
- `._events`: list of events [type: Object]

## Constructor
### Usage
```js
new emitterbuilder(options)
```
| **Parameters**            | **Default** | **Type** | **Description**        | **Optional** |
|:-------------------------:|:-----------:|:--------:|:----------------------:|:------------:|
| **`options`**             |             | object   | emitterbuilder options | true         |
| **`options.ignoreWarns`** | false       | boolean  | ignore warnings        | true         |

## Methods:

### on(name, fn) 
*event receiver/listener*

| **Parameters** | **Default** | **Type** | **Description**                | **Optional** |
|:--------------:|:-----------:|:--------:|:------------------------------:|:------------:|
| **`name`**     |             | string   | emit name                      | false        |
| **`fn`**       |             | function | function executed when emitted | false        |

### once(name, fn) 
*single-use event receiver/listener*

| **Parameters** | **Default** | **Type** | **Description**                | **Optional** |
|:--------------:|:-----------:|:--------:|:------------------------------:|:------------:|
| **`name`**     |             | string   | emit name                      | false        |
| **`fn`**       |             | function | function executed when emitted | false        |

### emit(name, data) 
*emitter*

| **Parameters** | **Default** | **Type** | **Description**                             | **Optional** |
|:--------------:|:-----------:|:--------:|:-------------------------------------------:|:------------:|
| **`name`**     |             | string   | emit name                                   | false        |
| **`data`**     |             | any      | data you'd like to transfer to the receiver | true   

### removeListener(name, fn) 
*removes a specific receiver/listener you created*

| **Parameters** | **Default** | **Type** | **Description**                                        | **Optional** |
|:--------------:|:-----------:|:--------:|:------------------------------------------------------:|:------------:|
| **`name`**     |             | string   | emit name                                              | false        |
| **`fn`**       |             | function | function executed by the receiver you'd like to delete | false        |

`⚠️ May not work properly ⚠️`

### removeAllListeners(name) 
*removes all listeners listening an emit name*

| **Parameters** | **Default** | **Type** | **Description**                                        | **Optional** |
|:--------------:|:-----------:|:--------:|:------------------------------------------------------:|:------------:|
| **`name`**     |             | string   | emit name                                              | false        |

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

