The goal of the [GTFS-realtime](https://developers.google.com/transit/gtfs-realtime/) specification is to provide both transit agencies and developers with a consistent way to exchange real-time public transit data.  Two specific features of GTFS-realtime is support for [vehicle positions](https://developers.google.com/transit/gtfs-realtime/vehicle-positions), which allow an agency to specify information about vehicle locations, and [trip updates](https://developers.google.com/transit/gtfs-realtime/trip-updates), which allow an agency to specify information about delays.

I want to make it easy to for developers to work with vehicle position and trip update information using the GTFS-realtime format, so I've put together a quick demo project that shows how to conume GTFS-realtime vehicle position and trip update feeds.

![Screen Shot](./wiki/ScreenShot.png)

In the demo project, I'll walk you through a simple Java-based program that consumes a GTFS-realtime feed and visualizes it on a map.

If you want to follow along at home, you can [download a ZIP of the source-code for the demo project](https://github.com/OneBusAway/onebusaway-gtfs-realtime-visualizer/zipball/master) or [import the code from the Git repository directly](https://github.com/OneBusAway/onebusaway-gtfs-realtime-visualizer).  The project is designed to be built with [Apache Maven](http://maven.apache.org/), so download that if you are interested in building and running the project.

## Running the Demo Project

Before we dig into how the demo application the works, let's see it in action!  After you've downloaded the code for the project, open up a terminal and change to the root directory of the project.  From there, run Maven to compile and package the application:

    mvn package

Now that the project has been built, you should be able to run the resulting application bundle:

    java -jar target/onebusaway-gtfs-realtime-visualizer-0.0.1-SNAPSHOT.jar \
      --vehiclePositionsUrl=http://developer.mbta.com/lib/gtrtfs/Vehicles.pb \
      --tripUpdatesUrl=http://developer.mbta.com/lib/gtrtfs/Passages.pb

This will start the application up using [MBTA's GTFS-realtime feeds](http://mbta.com/rider_tools/developers/default.asp?id=22393).  When the application starts, you should see a message like:

    =======================================================
    
      The GTFS-realtime visualizer server has
      started.  Check it out at:
    
        http://localhost:8080/
    
    =======================================================

So browse to [http://localhost:8080/](http://localhost:8080/) and take a look!  The map update uses a number of HTML5 technologies, so be sure to use a modern browser like [Google Chrome](https://www.google.com/chrome) for the best experience.  If all goes well, you should see a map of real-time vehicle positions that update over time.

## Digging into the Code

So how does this all work?  Let's look at the code!  Most of the work is done in the following class:

[org.onebusaway.gtfs_realtime.trip_updates_producer_demo.GtfsRealtimeProviderImpl](https://github.com/OneBusAway/onebusaway-gtfs-realtime-trip-updates-producer-demo/blob/master/src/main/java/org/onebusaway/gtfs_realtime/trip_updates_producer_demo/GtfsRealtimeProviderImpl.java)

The class does the following:

* Periodically downloads vehicle data from the SEPTA alert data-stream.
* Extracts vehicle information from the SEPTA data.
* Constructs a GTFS-realtime trip update and vehicle position for each vehicle in the original feed.
* Save the resulting GTFS-realtime feeds.

Let's step through the code for each of these steps.

We setup a recurring task that downloads data from the SEPTA vehicle data-stream.  The data comes in the form of an array of JSON objects:

    JSONArray vehicleArray = downloadVehicleDetails();

Next we create two `FeedMessage.Builder` objects that we will use to build the [FeedMessage](https://developers.google.com/transit/gtfs-realtime/reference#FeedMessage) that represents the GTFS-realtime feed for both trip updates and vehicle positions.  We use a convenience method from the OneBusAway GTFS-realtime library to setup a FeedMessage with a [FeedHeader](https://developers.google.com/transit/gtfs-realtime/reference#FeedHeader) already added.

    FeedMessage.Builder tripUpdates = GtfsRealtimeLibrary.createFeedMessageBuilder();
    FeedMessage.Builder vehiclePositions = GtfsRealtimeLibrary.createFeedMessageBuilder();

Next, we iterate over the SEPTA vehicle objects, extracting important information.

    for (int i = 0; i < vehicleArray.length(); ++i) {

      JSONObject obj = vehicleArray.getJSONObject(i);
      String trainNumber = obj.getString("trainno");
      String route = obj.getString("dest");
      String stopId = obj.getString("nextstop");
      double lat = obj.getDouble("lat");
      double lon = obj.getDouble("lon");
      int delay = obj.getInt("late");

We construct a [TripDescriptor](https://developers.google.com/transit/gtfs-realtime/reference#TripDescriptor) and [VehicleDescriptor](https://developers.google.com/transit/gtfs-realtime/reference#VehicleDescriptor), which will be used in both trip updates and vehicle positions to identify the trip and vehicle. Ideally, we would have a trip id to use for the trip descriptor, but the SEPTA api doesn't include it, so we settle for a route id instead.

      TripDescriptor.Builder tripDescriptor = TripDescriptor.newBuilder();
      tripDescriptor.setRouteId(route);

      VehicleDescriptor.Builder vehicleDescriptor = VehicleDescriptor.newBuilder();
      vehicleDescriptor.setId(trainNumber);

To construct our [TripUpdate](https://developers.google.com/transit/gtfs-realtime/reference#TripUpdate), we create a [StopTimeEvent](https://developers.google.com/transit/gtfs-realtime/reference#StopTimeEvent) for the arrival at next stop for the vehicle, with the specified arrival delay. We add the [StopTimeUpdate](https://developers.google.com/transit/gtfs-realtime/reference#StopTimeUpdate) to a TripUpdate builder, along with the trip and vehicle descriptors.

      StopTimeEvent.Builder arrival = StopTimeEvent.newBuilder();
      arrival.setDelay(delay * 60);

      StopTimeUpdate.Builder stopTimeUpdate = StopTimeUpdate.newBuilder();
      stopTimeUpdate.setArrival(arrival);
      stopTimeUpdate.setStopId(stopId);

      TripUpdate.Builder tripUpdate = TripUpdate.newBuilder();
      tripUpdate.addStopTimeUpdate(stopTimeUpdate);
      tripUpdate.setTrip(tripDescriptor);
      tripUpdate.setVehicle(vehicleDescriptor);

To finish off the TripUpdate, we create a new [FeedEntity](https://developers.google.com/transit/gtfs-realtime/reference#FeedEntity) to wrap the trip update and add it to the GTFS-realtime trip updates feed.

      FeedEntity.Builder tripUpdateEntity = FeedEntity.newBuilder();
      tripUpdateEntity.setId(trainNumber);
      tripUpdateEntity.setTripUpdate(tripUpdate);
      tripUpdates.addEntity(tripUpdateEntity);

To construct our [VehiclePosition](https://developers.google.com/transit/gtfs-realtime/reference#VehiclePosition), we create a [Position](https://developers.google.com/transit/gtfs-realtime/reference#Position) for the vehicle.  We add the position to a VehiclePosition builder, along with the trip and vehicle descriptors.

      Position.Builder position = Position.newBuilder();
      position.setLatitude((float) lat);
      position.setLongitude((float) lon);

      VehiclePosition.Builder vehiclePosition = VehiclePosition.newBuilder();
      vehiclePosition.setPosition(position);
      vehiclePosition.setTrip(tripDescriptor);
      vehiclePosition.setVehicle(vehicleDescriptor);

To finish off the VehiclePosition, we create a new [FeedEntity](https://developers.google.com/transit/gtfs-realtime/reference#FeedEntity) to wrap the vehicle position and add it to the GTFS-realtime vehicle positions feed.

      FeedEntity.Builder vehiclePositionEntity = FeedEntity.newBuilder();
      vehiclePositionEntity.setId(trainNumber);
      vehiclePositionEntity.setVehicle(vehiclePosition);
      vehiclePositions.addEntity(vehiclePositionEntity);

We build out the final GTFS-realtime feeds and save them for later.

    _tripUpdates = tripUpdates.build();
    _vehiclePositions = vehiclePositions.build();

We've now got GTFS-realtime trip update and vehicle position feeds!

Of course, we've left out a few details.  We take advantage of a couple of OneBusAway libraries to simplify our application:

* The [onebusaway-gtfs-realtime-api](https://github.com/OneBusAway/onebusaway-gtfs-realtime-api/wiki) module provides pre-packaged Java classes generated from the [GTFS-realtime protocol buffer definition](https://developers.google.com/transit/gtfs-realtime/gtfs-realtime-proto).
* The [onebusaway-gtfs-realtime-exporter](https://github.com/OneBusAway/onebusaway-gtfs-realtime-exporter/wiki) module provides a quick and easy mechanism to share a GTFS-realtime feed through an embedded webserver or to just write it to a file.  We use the module to share the GTFS-realtime alerts feed at the [http://localhost:8080/alerts](http://localhost:8080/alerts) url.

## Next Steps

We provided this demo application as an example that you can build on when generating your own GTFS-realtime feed.  The format of your vehicle data source may differ, but hopefully we've given you a simple model that you can adapt to produce your own feed.