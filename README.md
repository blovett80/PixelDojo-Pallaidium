# PixelDojo for Pallaidium

Generate a still, animate it and edit the resulting shot inside Blender’s Video Sequence Editor. This connector adds six models to [Pallaidium](https://github.com/tin2tin/Pallaidium) through its remote backend interface. PixelDojo runs the models in the cloud. The connector uses Blender’s Python standard library.

## Installation

1. Install a version of Pallaidium that supports [remote connectors](https://github.com/tin2tin/Pallaidium/tree/main/remote_backends). Check that its add-on directory contains `remote_backends/_adapter_http.py`.
2. Download [PixelDojo-Pallaidium.zip](https://github.com/blovett80/PixelDojo-Pallaidium/releases/latest/download/PixelDojo-Pallaidium.zip). Extract it and copy the three files inside `remote_backends` into Pallaidium’s existing folder of the same name. Keep the other files in that folder. This ZIP goes inside Pallaidium. Blender cannot install it as a separate add-on.
3. Restart Blender. Open **Edit → Preferences → Add-ons → Pallaidium → Remote Backend**. Set **Model Source** to **Remote** or **Local & Remote**.
4. Select **PixelDojo** and enter a [PixelDojo API key](https://pixeldojo.ai/api-platform) in **Remote Backend Key**. Click **Start Backend**. If the model list is stale, click **Refresh Models**. Six models should appear. Discovery is free.

## Try a shot

Choose the remote PixelDojo Image model and enter “A red sailboat on an alpine lake at dawn, mountain reflections, wide landscape.” Generate one still. Select it as the starting frame for PixelDojo Video and set 72 frames at 24 fps. Enter “The sailboat glides forward, ripples spreading across the water.” Generate to add a three-second shot. Select a short clip for the editing tools.

| Model in Blender | Input | Result |
| --- | --- | --- |
| Image | Text | One still |
| Edit image | Still and prompt | A new version of the still |
| Video | Text and optional first frame | 1–20 seconds at the 720p tier |
| Edit clip | MP4 or MOV up to 15 seconds and prompt | A new version of the clip |
| Extend clip | Short MP4 or MOV and prompt | The original plus 2–10 seconds |
| Upscale to 1080p | MP4 or MOV up to 40 seconds and 50 MB | Higher-resolution clip |

Video and extension length use frames divided by fps, rounded to a whole second. For extension choose a source between 2 and 14 seconds. Dimensions map to the nearest supported aspect ratio. The provider may round pixel dimensions and frame counts. Pallaidium uses a `.png` filename for remote stills even when the service returns JPEG data. Blender reads the file contents. Use Save As to convert for tools that require PNG data.

## Credits and privacy

- Generating spends [PixelDojo credits](https://pixeldojo.ai/api/v1/models). Displayed costs are estimates. Clip processing uses measured duration. Extension bills the full output, including the original footage.
- Prompts and selected source files are sent to PixelDojo. Export a short segment first if you want to exclude footage outside a timeline selection.
- Pallaidium shares its key field across adapters. Clear the field before switching providers or sharing queue data. The connector binds to loopback and does not log request URLs or put keys in launch arguments.
- Stop Backend ends the local process. A cloud job already submitted can still complete and consume credits. Check your account before retrying.

## Development

The adapter implements Pallaidium’s v0.1 backend contract. It sends uploads to `/api/v1/upload`, submits one job through `/api/v1/models/{apiId}/run` and polls `/api/v1/jobs/{jobId}`. Downloads use a separate request without API credentials.

For offline tests, copy `test_pixeldojo.py` into the Pallaidium root alongside the installed connector and run `python3 test_pixeldojo.py` there. The tests use Pallaidium’s own HTTP client and a local mock API. No live key is required.

To uninstall, stop the backend, select another adapter, remove the three PixelDojo files and restart Blender. A Pallaidium update may require copying them back.

## License

GPL-3.0-or-later, matching Pallaidium. See [LICENSE.txt](LICENSE.txt).
