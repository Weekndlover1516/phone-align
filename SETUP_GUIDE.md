# Phone Align: setup and use guide

Everything you need to go from files to a finished toe alignment, at no cost.

## 1. What you have

- **phone-align-site.zip**: the app. Unzip it, and the folder holds `index.html`, `sw.js`, `manifest.webmanifest`, three icon PNGs, `README.md` and a hidden `.nojekyll` file. Together they are the whole app; no server code, no build step.
- **S24U_align_jig_onepiece.stl**: the one-piece jig for the Galaxy S24 Ultra.
- **make_jig_onepiece.py**: the generator, if you ever need to change the jig (case thickness, standoff, tip width).

## 2. Print the jig

- Load the STL in Bambu Studio as it is: it is already standing upright (175 mm tall, fits the A1 mini).
- No supports. The arms are angled at 45° so they print cleanly.
- PETG is best (stiffer when warm, a garage in summer). PLA is fine.
- 4 walls, 25% gyroid infill, 0.2 mm layers, brim on (it is tall and narrow).
- When it is done: slide the phone in from the top until it sits on the bottom stop, and put a rubber band or hair tie around the top through the two notches. The band stops the phone sliding when the jig is turned over.
- If the phone is in a case, measure the case thickness, set `CASE_T` in the generator and re-export (or just use the phone without its case; that is the most accurate).

## 3. Host the app for free (GitHub Pages)

The phone only shares its motion sensors with pages served over **https**, so the app has to live on a real web address. GitHub Pages is free and permanent. No git or command line needed; it is all done in the browser.

1. Go to **github.com** and sign in (or create a free account).
2. Click **+** (top right), then **New repository**. Name it `phone-align`, set it to **Public**, and click **Create repository**. Free accounts can only publish Pages from public repositories.
3. On the new, empty repository page, click **uploading an existing file**.
4. Unzip `phone-align-site.zip` on your computer, select every file inside the folder, and drag them onto the upload area. On Windows, turn on "Hidden items" in File Explorer's View menu so `.nojekyll` is included (the app still works without it).
5. Click **Commit changes**.
6. Open the repository's **Settings** tab, then **Pages** in the left menu.
7. Under **Build and deployment**: Source **Deploy from a branch**, Branch **main**, folder **/(root)**. Click **Save**.
8. Wait a minute or two and refresh the Pages settings. The address appears at the top: `https://<your-username>.github.io/phone-align/`. It can take up to 10 minutes the first time.

**Updating later:** open the repository, **Add file > Upload files**, drop in the changed files (they replace the old ones), commit. Also change `VERSION` at the top of `sw.js` (for example `align-v2`) so phones fetch the new version instead of the cached one.

**Quicker alternative:** Netlify Drop (app.netlify.com/drop). Drag the unzipped folder onto the page and you get an https address in seconds. Sign up for a free Netlify account and claim the site straight away, otherwise it is deleted within the hour.

## 4. Put it on the phone

1. On the S24 Ultra, open the address in **Chrome** (not inside another app's built-in browser).
2. Tap anywhere. The dot next to the car name turns green when the sensors are live.
3. Chrome menu (three dots) > **Add to Home screen** > **Install**. It now opens full screen like a normal app and works offline in the garage once it has loaded once.

## 5. First-time setup (about 3 minutes, once)

Open **Setup** (gear icon).

1. **Accelerometer zero.** Phone out of the jig, flat on a solid table, screen up. Tap Start, wait for the beep, flip it screen down on the same spot, wait for the beep.
2. **Gyro scale.** Phone in the jig. Hold the jig flat against a wall with the phone right way up and mark its position with tape. After the beep, lift it, turn it one full turn **clockwise** (as seen from above) and put it back on the marks. This corrects the gyro's small counting error, which matters because the toe lap turns the phone right round the car.
3. **Car.** Set the name and rim size, and pick the factory spec. The BMW E36 standard-suspension spec (from 1995) is built in: front total toe 0°18′ ±8′, rear total toe 0°24′ ±6′. For the other cars choose Custom and type in the spec from the workshop manual, or leave the targets at zero.
4. **Floor slope** (optional, camber only). Park where you will always park for alignment and run it once.

The first toe lap also teaches the app your jig: it includes "flip" readings, and after that the laps get shorter.

## 6. Measure toe

**Prepare the car**
- Flattest floor you have. Tyre pressures set.
- Wheels straight, steering wheel centred.
- Roll the car a metre back and forth so the suspension settles.

**The lap**
1. On the home screen choose **Toe** and tap **Measure toe on all four**.
2. Follow the voice and the screen: front left, front right, rear right, rear left, then front left again. That last one lets the app measure and remove gyro drift.
3. At each wheel: jig **level along the top of the rim**, one tip either side of 12 o'clock, both tips on the flat metal face of the lip. Let go or hold it very lightly. It captures by itself when it is still and level, then beeps.
4. Chalk a mark at each tip the first time. Every later reading goes on the same marks.
5. Walk at a normal pace. The lap takes about a minute; a much slower lap means more drift.

**Reading the result**
- Each wheel is drawn with its toe exaggerated ten times so you can see which way it points. Green is in spec, red is out.
- **Front toe** and **Rear toe** are axle totals, positive = toe-in.
- **Front L vs R**: if the two front wheels are not equal, the steering wheel will sit off centre when driving straight. Set them equal.
- Rear toe per wheel and the thrust angle need the optional body reference (Setup > Options).

## 7. Adjust toe

1. Tap the wheel you want to adjust (for example front left), then **Adjust toe live**.
2. The app first asks for a quick reference reading on the wheel on the same side (rear left). This resets drift.
3. Put the jig on the wheel you are adjusting. The big number now updates live against the target band.
4. Loosen the tie rod lock nut, turn the tie rod a small amount, put the jig back on its chalk marks and read. Repeat until it is in the green band.
5. To keep the steering wheel centred, split the correction between the left and right tie rods.
6. Tighten the lock nuts, roll the car back and forth, and run a fresh full lap to confirm.

**For the best accuracy:** after the confirming lap, roll the car forward until the wheels have turned half a revolution and run one more lap. If the two laps agree within about 0.05°, trust the average. History keeps every lap.

## 8. Camber and caster (optional)

- **Camber:** choose Camber or Both on the home screen. The jig goes **upright on the front edge of the rim**. Tap a wheel for live camber while adjusting.
- **Caster** (front wheels): tap a front wheel > Measure caster. Steer about 20° left and take a level reading and an upright reading, then the same at about 20° right. The gyro measures the real steering angle, so it does not need to be exact. Turn plates, or two greased plastic bags under the front tyres, help the tyres turn without scrubbing. On the E36 caster is not adjustable; a big left-right difference points to bent or worn parts.

## 9. Troubleshooting

- **"Sensors not available" or the dot stays red:** the page must be opened directly in Chrome over https. Not from a file, not inside a messaging app's browser.
- **"Gyro drift was high":** redo the lap a little quicker, and keep the phone away from the engine bay heat and big magnets.
- **It never captures:** the jig is moving or not level. Check the level bar on screen, let go of the jig, or tap Capture to force it.
- **Readings differ lap to lap by more than 0.1°:** tips not on the same spots, a tip on the tyre bead, or the phone moving in the jig. Use chalk marks and the rubber band.
- **New version not showing after an update:** change `VERSION` in `sw.js`, upload it, then close and reopen the app twice.

## 10. Safety and limits

- This is a careful DIY tool, not a calibrated alignment rack. Check your first result against a shop alignment once, so you know how far you can trust it.
- Chock the wheels, and never work under a car held up only by a jack.
- After adjusting, test drive somewhere quiet: the car should track straight with the steering wheel centred.
