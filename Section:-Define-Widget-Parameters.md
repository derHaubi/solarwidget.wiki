This Section gives the posibility to Change the Visualization at least a bit.

```javascript       
        //define Widget-Parameters
        var wP = {};
        wP.nrAnimCircles = 3; //currently NOT changable
        wP.pos = {
            "invX": 180,
            "invY": 200,
            "prodX": 180,
            "prodY": 45,
            "gridX": 45,
            "gridY": 125,
            "batX": 45,
            "batY": 300,
            "houseX": 300,
            "houseY": 125,
            "carX": 300,
            "carY": 300,           
        };
        wP.textPosDeltas = {
            "prod_text_watt": [0, 20],
            "grid_text_watt": [0, -45],
            "bat_text_watt": [0, -45],
            "house_text_watt": [0, -45],
            "car_text_watt": [0, -45],
            "car_text_perc": [0, 30],
        };
        wP.maxVals = {
            "prod": 17000,
            "grid": 12000,
            "bat": 8000,
            "house": 10000,
            "car": 11000
        };
        wP.pathes = {};
        calculatePaths();
```
## wP.nrAnimCircles
This is currently not changeable and needs to be set to "3". Plan is, to give the possibility how many Circles should run on a FlowLine.
This Value is currently used to Clone the SVG-Circle Elements when the widget is initialized.

## wP.pos
Position of the Main SVG-Elements Inverter, Grid, House, Battery and Car.
The Position is given relative to the ViewBox of the SVG
```html
<svg viewBox="0 0 345 345" xmlns="http://www.w3.org/2000/svg" width="100%" height="100%">
````
### Example
invX/Y = 180/200 => shows Inverter 180 from Left of SVG-View-Box and 200 from Top

## wP.textPosDeltas
These Values are used to calculate the Position of the SVG-Text-Elements which are Displayed within or on Top/Bottom of the Main-Object-SVGs.
It is calculated as follows(example the Watt-Text in the Production SVG):

```javascript
x = wP.prodX + wP.textPosDeltas.prod_text_watt[0] // => 180 + 0 = 180
x = wP.prodY + wP.textPosDeltas.prod_text_watt[1] // => 45 + 20 = 65
```

## wP.maxVals
Here the maximum Values can be defined. For example in this Case:
* max. Production = 17 kW (17.000W)
* max. allowed delivery to Grid = 12 kW
* max. Battery charge/discharge = 8 kW
* max. Consumption of House = 10 kW (just an estimated Value :))
* max. delivery to Car by Wallbox = 11 kW

These Values are used to calculate the size of the Circles running on the FlowLine.

## wp.pathes
The Pathes for the FlowLines are calculated, when the Widget gets initialized. This is done in Function
```javascript
calculatePaths();
```
This Function delivers for all Line relevant Objects (prod, grid, house, bat, car) the start the Animation Path for the Circle-SVGs.