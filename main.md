Hello! Lets start..

# Base
|Name|Desc|
|-|-|
|**getColorFilter()**|Return current color filter.|
|**setColorFilter(_int_ color)**|Sets color filter.|
|**fadeIn([_int_ color, _int_ speedMult])**|Changing colorFiler for low key color to higher. Will Stop at 0xFFFFFF.|
|**fadeOut[_int_ color, _int_ speedMult])**|Changing colorFiler for hight key color to lower. Will Stop at color box color.|
|**debugPrint(_string_ toPrint, [_int_ sleepDuration])**|Stops runtime and priting debug info.|
|**getID()**|Getting random ID that required by several functions.|
|**read(_string_ path)**|Returns readed data from file.|
|**write(_string_ path, string: data)**|Writing data to file.|
|**busyLoop(_float_ duration)**|Use this istead of os.sleep when you need 0.03 sleep.|
|**inputHandler()**|Returns input handler. Have several parameters, will return to them later|
|**text(_int_ x, _int_ y, _int_ color, _string_ text)**|Creates text, return ID of UI object.|
|**panel(_int_ x, _int_ y, _int_ width, _int_ height, _int_ color)**|Creates panel, return ID of UI object.|
|**waitTillET(_int_ ET_ID, _function_ method)**|Executes function when ExecuteEveryTime script ends.|
|**removeFromET(_int_ ET_ID)**|Removes ET script. Will execute one more time before deleting.|
|**tick()**|Game tick. Update UI and execute ET scripts.|
|**playSound(_string_ name, [_bool_ fadeIn])**|Starting playng sound. 1 at time|
|**stopSounds()**|Stops all sounds.|
|**deepcopy(_table_ original)**|Will copy table nice way, returns copied.|
|**invoke(_function_ callback, _float/int_ time)**|Will plan to call callback function at os.clock+time|
|**exit()**|Exiting. Thats all. Real.|
## inputHandler
|Type|Name|Desc|
|-|-|-|
|_string_|**.text**|Text that was inputed. ITS NOT UI, ITS VALUE.|
|_int_|**.maxInputLen**|Max amount of symbols in .text.|
|_function_|**.onInputFinished(_function_ callback)**|When player press Enter key. Will close handler|
|_function_|**.close()**|Closing handler|
## UI
Ui is big table that looks like this:

`{142364 = {type = 2, x = 30, y = 21, text = "Свободу зекам!", color = 43215}, 14543 = {...}, 5658403 = {...}}`

To change something in UI object, use ID that create function will return you

```
text1ID = text(30, 21, 0xAA0000, "Свободу зекам!")
UI[text1ID].text = "Забанен пермачём"
UI[text1ID].color = 0x00AA00
```
## Communication betwen scripts
`scripts` table contains all scripts table.
Script:
```
local a = 5
beer = true
function drink()
  beer = false
end
```
Table that we get:
`{beer = true, drink = function}`
When we change public parameter, inner functions will get it. 

First script "/Manager.lua":
```
data = "Hello зек!"
function updateData()
  debugPrint(data)
end
updateData()
```
Second "/NoName.lua":
```
function jail()
  scripts["Manager"].data = "Hello я!"
  scripts["Manager"].updateData()
end
```
Return:
```
>> Hello зек!
>> Hello я!
```
Very cool, right?)

## Thread functions
`callEverytime` table.
```
local ID = getID()
local i = 1
callEverytime[ID] = function()
  i = i + 1
  if i > 200 then
    removeFromET(ID)
  end
  debugPrint(i,0.025)
end
```
Returns:
```
>> 1
>> 2
>> 3
...
>> 199
>> 200
>> 201
```
Will executing while app running. Maybe at future will bind it to event.timer. Idk.