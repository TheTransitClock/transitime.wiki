I am going to use a weeks worth of arrival departure data from HART and a single days worth of avl data for the test runs. 

I will first look at the stoppathpredictions for an single stoppath on a single route to ensure we are getting stable/reasonable values.

Going to pick a single route to work on. Need to first check that arrival and departures are generated consistently and they are in the correct order for the route. 

The arrival and departures are not in the correct order for Route 1. This brings me back to the Matchers and having a setting for max speed as per the notes page. 

I have now commited the change for max speed. 

Set maxDistance to segment to 100 from 300 and this improved things. Going to check Route 2. 

Some vehicles becoming unpredicatble as too early or late. Changing allowableEarlySeconds and allowableLateSeconds to 1200 seconds each.

Direction needs to be included in cache key for a trip in TripDataHistoryCache.

Kalman looks at last vehicle but should it have a cut off point where this is not taken into account say if it is over an hour old?

I have added a new PlaybackPredictionAccuracyModule that records prediction accuracy when playback run at full speed.

As this branch has scheduled and frequency based support need to run a sample for each and check both against GTFS-realtime validator. 