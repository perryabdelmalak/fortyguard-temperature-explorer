# FortyGuard Temperature Explorer

My first real API project. I used the FortyGuard Temperature API to pull a heatmap of a small area in Oswego County, NY, and turned the result into a chart.

![Temperature map of Oswego County tiles](chart.png)

## What it does

The script sends a polygon (a small rectangle in Oswego County) to the FortyGuard API and asks for the temperature there on July 15, 2024 at 2pm. The API doesn't answer right away: it gives back an `activity_id`, processes the request in the background, and I keep checking until it's done. When it finishes, the script saves the temperature tiles to `sample_output.json` and draws the map you see above as `chart.png`.

## What I learned

- **REST APIs**: how to send a POST request with a JSON body and headers, and how the `api-key` header handles authentication.
- **JSON**: the response is GeoJSON, a FeatureCollection where each feature is one tile with a polygon and an average temperature. I practiced navigating nested dicts to get the data out.
- **Polling**: some APIs work asynchronously. Instead of getting the answer immediately, you submit a job, get an ID, and check the status endpoint in a loop until it says "Completed". I also learned why you save the result: completed calls cost credits, so re-running analysis on a saved file is free.
- **Environment variables**: keeping the API key out of the code with `FORTYGUARD_API_KEY`, so the key never ends up on GitHub.
- **matplotlib**: drawing the tiles as colored polygons with a colorbar.

## How to run it

```bash
pip install requests matplotlib
export FORTYGUARD_API_KEY="your-key-here"   # Windows CMD: set FORTYGUARD_API_KEY=your-key-here
python temperature_api.py
```

You need a FortyGuard API key. The script will stop with a clear message if the environment variable is missing.

## Sample output

`sample_output.json` is a real response I got from the API: 159 tiles covering the area, each with `average_temperature`, `min_temperature` and `max_temperature` (around 29.5 to 30.7 °C for this summer afternoon). `chart.png` is the map the script draws from it, cooler tiles in blue to the west and warmer ones in red to the east.

## Notes

The example polygon in FortyGuard's official quickstart (a block in Manhattan) returned an `OUT_OF_COVERAGE` error when I tried it, so this project uses a location in Oswego County, NY that I verified is covered. If you try a different area and get a 400 with `OUT_OF_COVERAGE`, that's what it means: the API has no data there yet.
