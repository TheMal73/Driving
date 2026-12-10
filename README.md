# Brake! – a driving reaction-time test

A browser game that measures how quickly you react to a hazard while driving at 30 mph.
Pedestrians, children on scooters and animals step out in front of the car. Brake as fast as
you can by pressing **Space** or tapping the red **BRAKE** button.

Open `index.html` in a browser. There's nothing to install or build.

## How it works

* Each drive has **5 hazards**: a pedestrian, a running child, a child on a scooter, a dog, a cat,
  a deer, a rabbit or a duck. They come from either side of the road at unpredictable moments.
* Your **reaction time** runs from the moment the hazard starts moving towards the road to the moment you brake.
  It is accurate to roughly one screen refresh (about 16 ms).
* If you're too slow, you **crash**. If you brake when nothing has stepped out, for example for a
  person or animal that stays on the pavement, it counts as a **false brake**.
* The results screen shows your average and fastest times, crashes and false brakes. It also turns your
  average into a thinking distance at 30 mph and compares that with the Highway Code's 9 m.
  Your best clean average is saved in the browser.

## Scenery: drawn road or Google Street View

The default scenery is a drawn suburban street that needs no setup.

To drive through real **Street View imagery**, choose *Google Street View imagery* on the start
screen and paste a Google Maps Platform API key. The key needs these APIs turned on:

* **Maps JavaScript API**, used to follow the road from one panorama to the next
* **Street View Static API**, which supplies the images

The game starts at the place you choose, then follows the road forward one panorama at a time.
Hazards are drawn on top of the photos. The key is stored only in your browser's localStorage.
Restrict it to your site's address (HTTP referrer) in Google Cloud Console. Google bills per
Street View image, and one game uses roughly 50–100 images.

If Street View can't load (bad key, or no imagery near the chosen spot), the game falls back to the drawn road.
