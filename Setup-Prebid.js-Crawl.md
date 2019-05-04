### 1. Setup the Prebid.js fork of OpenWPM:
```
git clone git@github.com:mercator-working-group/OpenWPM.git -b prebid-js
cd OpenWPM
./build-extension.sh
cd -
```
Follow upstream docs to perform a local demo crawl: https://github.com/mozilla/OpenWPM/wiki/Running-OpenWPM-natively-on-macOS as per:

```
source venv/bin/activate
export FIREFOX_BINARY="$(PWD)/Nightly.app/Contents/MacOS/firefox-bin"
python demo.py
```

### 2. Setup the Prebid.js fork of the OpenWPM instrumentation

Run in a the parent folder of the OpenWPM folder from above, so that OpenWPM and openwpm-webext-instrumentation are next to each other in the same directory:
```
git clone git@github.com:mercator-working-group/openwpm-webext-instrumentation.git -b prebid-js
cd openwpm-webext-instrumentation
npm i
npm run build
npm run rsync-built-files-to-adjacent-openwpm-repo
cd -
cd OpenWPM
./build-extension.sh
```

### 3. Run manual test mode (without any custom extension installed) to see what is being collected:
```
python -m test.manual_test
```
Browser around to various sites and check the Browser Console for what is being picked up by the instrumentation. (No sqlite db will be populated in manual test mode.)

A test page specifically testing Prebid.js is available at [http://localtest.me:8000/test_pages/prebidjs.html](http://localtest.me:8000/test_pages/prebidjs.html)

### 4. Use a modified demo crawl script to collect data for analysis:

Add URLs to the sites array in `demo-prebidjs.py` then run it:
```
python demo-prebidjs.py
```
-> Collected data is now available in `~/Desktop/openwpm/prebidjs/crawl-data.sqlite`