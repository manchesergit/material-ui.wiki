To test that a given component meets accessibility requirements the following method should be used :
* Navigate to the example page of the component on your local build of material-ui
* Run WAVE
    * 25 alerts are expected for **"Broken same-page link"** as they are the sidebar drawers and not the components
    * If the page has any pop outs e.g. menu or dialog, expand them and repeat
    * Reload the page to remove the WAVE tags
* Run Lighthouse accessibility audit
    * Switch back into a none mobile view mode
* Run aXe
    * If the page has any pop outs e.g. menu or dialog, expand them and repeat
* Components should be navigable with the keyboard alone

At this time no audio test can be performed.