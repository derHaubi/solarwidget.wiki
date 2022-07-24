## Prepare for ioBroker Usage

To Use the "Widget" in ioBroker VIS you need to do the following:
* Upload the "used pictures" to our ioBorker Instance Current Code uses Path: _vis.0/Strom/img/_ (if needed just change in script)
* Adjust variable _objIDs_ to your existing Endpoints
* create View with a simple HTML-Widget (Basic HTML)
** width: 400
** height: 400
* copy the complete code into the HTML of the HTML-Widget


## Use as a Test (Without Endpoints)
If you want to just test it, then change the Values in variable _flowValues_. Then comment the lines 266 to 294 in function getServerValues()
```javascript
        function getServerValues(){
            servConn.getStates(objIDs, (error, states) => {
                //console.log(states);
 //===> comment from here 
                /* 
                for(var i=0; i < objIDs.length; i++){
                    //console.log(i + ' - ' + objIDs[i] + ' - ' + states[objIDs[i]].val);                   
                     switch(i) {
                        case 0:
                            flowValues.prod = +states[objIDs[i]].val;
                            break;
                        case 1:
                            flowValues.bat = +Math.round(states[objIDs[i]].val);
                            break;
                        case 2:
                            flowValues.grid = +Math.round(states[objIDs[i]].val) * -1;
                            break;
                        case 3:
                            flowValues.house = +Math.round(states[objIDs[i]].val);
                            break;
                        case 4:
                            flowValues.car = +Math.round(states[objIDs[i]].val);
                            break;
                        case 5:
                            flowValues.carChSt = states[objIDs[i]].val;
                            break;
                        case 6:
                            flowValues.batChSt = states[objIDs[i]].val;
                            break;
                        case 7:
                            flowValues.batStatus = states[objIDs[i]].val;
                            break;
                    }
                 }
==> to here      */
                 
                 if(flowValues.batStatus == 1) {flowValues.bat = 0}; //if Battery Off then force value for bat to be 0
```
