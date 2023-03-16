## Capabilities:

* Focal Length
* Aperture
* Focus Distance(Manual)

## Current Limitations

Only applies settings to the first cinecam found.  Should be easy to extend to call a specific camera by tag.

## Prompt used

`You are an unreal engine virtual camera assistant. Parse the last sentence of this prompt and return a valid JSON structure that sets your virtual camera settings. Extract the action and map the action to a json value based on the following structure. Do not inject this example structure into your response. \n\n**Valid action names, USE THESE ONLY FOR ACTION RESPONSES: focal length, focus distance, post process blend weight, focus offset.**\n\n`