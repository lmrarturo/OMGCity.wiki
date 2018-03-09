## How to call another function in different script
`myObject.GetComponent<MyScript>().MyFunction();`

In this case the script is called: "newCar.cs"



## List of types of Vehicles available
* ambulance
* Autobus
* bus
* garbageTruck
* policeCar
* genericCar [random color]

## Instantiate new vehicle

`result = generateNewVehicle("nameOfTheVehicle");`

where result is bool, is true if the vehicle was instantiated correctly or false if the vehicle wasn't instantiated