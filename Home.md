<html><body>
<!--StartFragment--><li class="tabs-menu-item json is-active" role="presentation"><span class="devtools-tab-line"></span></li><li class="tabs-menu-item rawdata " role="presentation"><span class="devtools-tab-line"></span></li><span class="devtools-tab-line"></span><div id="json-panel" style="visibility: visible; height: 100%;" class="tab-panel-box" role="tabpanel" aria-labelledby="json-tab"><div class="tab-panel json"><div class="jsonPanelBox tab-panel-inner"><div class="toolbar"></div></div></div></div><div class="toolbar"><div class="devtools-separator"></div><div class="devtools-searchbox"><input class="searchBox devtools-filterinput" placeholder="Filtrar JSON" value=""></div></div><div class="panelContent">

  |  
-- | --
0 |  
id | "34fdec5b89347b87"
type | "tab"
label | "Part 1"
disabled | false
info | ""
env | []
1 |  
id | "f6ca39c533ac20b2"
type | "inject"
z | "34fdec5b89347b87"
name | "Hello world"
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "Hola Mundo"
payloadType | "str"
x | 120
y | 120
wires |  
0 |  
0 | "25f5bf63ad739c02"
2 |  
id | "25f5bf63ad739c02"
type | "debug"
z | "34fdec5b89347b87"
name | "Hello world"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 370
y | 120
wires | []
3 |  
id | "da02b2a932b0be43"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | "1111"
payload | "1010"
payloadType | "num"
x | 120
y | 240
wires |  
0 |  
0 | "6223a521c9f98adb"
4 |  
id | "6223a521c9f98adb"
type | "debug"
z | "34fdec5b89347b87"
name | "Number and Number the Topic"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 430
y | 240
wires | []
5 |  
id | "4c721649c58db94c"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "10"
payloadType | "str"
x | 110
y | 180
wires |  
0 |  
0 | "59c36ccdd9e10e14"
6 |  
id | "59c36ccdd9e10e14"
type | "debug"
z | "34fdec5b89347b87"
name | "Number"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 360
y | 180
wires | []
7 |  
id | "dd26e4789eaa5805"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "true"
payloadType | "bool"
x | 110
y | 300
wires |  
0 |  
0 | "e5a9baeb129784c2"
8 |  
id | "0d2bc2b970f3b4d2"
type | "comment"
z | "34fdec5b89347b87"
name | "INJECT"
info | ""
x | 110
y | 20
wires | []
9 |  
id | "e5a9baeb129784c2"
type | "debug"
z | "34fdec5b89347b87"
name | "TRUE"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 350
y | 300
wires | []
10 |  
id | "ec47c0cf6f8939a8"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "false"
payloadType | "bool"
x | 110
y | 380
wires |  
0 |  
0 | "ca225e31d51416c5"
11 |  
id | "ca225e31d51416c5"
type | "debug"
z | "34fdec5b89347b87"
name | "False"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 350
y | 380
wires | []
12 |  
id | "d1a8a735633a5ae1"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | "10"
topic | ""
payload | "hello Cyndell"
payloadType | "str"
x | 110
y | 460
wires |  
0 |  
0 | "9be4a0cb1529fbd2"
13 |  
id | "9be4a0cb1529fbd2"
type | "debug"
z | "34fdec5b89347b87"
name | "Hello"
active | true
tosidebar | true
console | false
tostatus | false
complete | "payload"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 330
y | 460
wires | []
14 |  
id | "69681a57c4e856bf"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | true
onceDelay | 0.1
topic | ""
payload | ""
payloadType | "date"
x | 130
y | 80
wires |  
0 |  
0 | "34e141b68954fc53"
15 |  
id | "34e141b68954fc53"
type | "debug"
z | "34fdec5b89347b87"
name | "debug 1"
active | true
tosidebar | true
console | false
tostatus | false
complete | "false"
statusVal | ""
statusType | "auto"
x | 360
y | 80
wires | []
16 |  
id | "540bed3f725dcae8"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "\"Hola a todos\""
payloadType | "json"
x | 110
y | 540
wires |  
0 |  
0 | "a73323bfaea2e8fa"
17 |  
id | "a73323bfaea2e8fa"
type | "debug"
z | "34fdec5b89347b87"
name | "debug 2"
active | true
tosidebar | true
console | false
tostatus | false
complete | "Hola a todos"
targetType | "msg"
statusVal | ""
statusType | "auto"
x | 360
y | 520
wires | []
18 |  
id | "cf5652e7718280d8"
type | "inject"
z | "34fdec5b89347b87"
name | ""
props |  
0 |  
p | "payload"
1 |  
p | "topic"
vt | "str"
repeat | ""
crontab | ""
once | false
onceDelay | 0.1
topic | ""
payload | "\"0000\""
payloadType | "bin"
x | 130
y | 600
wires |  
0 |  
0 | "fb86ed59ddbb7ccf"
19 |  
id | "fb86ed59ddbb7ccf"
type | "debug"
z | "34fdec5b89347b87"
name | "debug 3"
active | true
tosidebar | true
console | false
tostatus | false
complete | "false"
statusVal | ""
statusType | "auto"
x | 360
y | 580
wires | []

</div><!--EndFragment-->
</body>
</html>