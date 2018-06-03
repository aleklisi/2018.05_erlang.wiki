# Module:
	database
## API:
###        init/0,            
			initializes Database
###        terminate/0,            
			shutdowns down and cleans up after Database
###        insert_measurement/3,
			inserts Temperature (first argument) and Humidity (second anrgument) with date and time (sugested format {{Year, Month, Day}, {Hour, Minute, Second}}) (third argument) to Database
###        get_measurements/0,
			returns list of measurements (recommended [{measurement,{{Year, Month, Day}, {Hour, Minute, Second}},Temperature,Humidity}])
###        get_measurements/1]
			returns list of measurements (recommended [{measurement,{{Year, Month, Day}, {Hour, Minute, Second}},Temperature,Humidity}]) and allows to filter them by passing Filtering function as argument
			
in all cases Year, Month, Day, Hour, Minute, Second are integers
Temperature is int greater than -274
Humidity is int between 0 and 100 (expressed in percent)

# Module:
	website
## API:
###		get_web_address/0
			returns address of website that displays result graph
## Additional Requirements:
	Sets website with graph of measurements in time

# Module:
	measure_temperature
## API:
### get_temperature/0
		gets temperature from sensor, if needed recalculates it to Celcius

# Module:
	measure_humidity
## API:
### get_humidity/0
		gets humidity from sensor, if needed recalculates it to percent (%) value

# Module:
	notifier
## API:
### notify/2
			sends notification where takes following arguments:
				notification message is string or binary
				notification type is an atom

# Module:
	logics
## API:
### init/0
			starts logics module that will monitor new measurements and check for notification condition,
			if notification condition becomes true it calls for notifier:notify/2
### terminate/0
			shutdowns down and cleans up after logics