"""
temperature_api.py

My first project with the FortyGuard Temperature API.

What this script does:
  1. Submits a small area in Oswego County, NY to the FortyGuard heatmap API.
  2. Waits while the API processes the request (it runs in the background).
  3. Saves the temperature tiles to sample_output.json.
  4. Draws a colored map of the tiles and saves it as chart.png.

To run it:
  pip install requests matplotlib
  export FORTYGUARD_API_KEY="your-key-here"   # on Windows: set FORTYGUARD_API_KEY=your-key-here
  python temperature_api.py
"""

import json
import os
import sys
import time

import requests

# ----------------------------------------------------------------------------
# Configuration
# ----------------------------------------------------------------------------

# The API key is read from an environment variable so it never lives in the
# code itself. Committing a key to GitHub would let anyone use (and pay for)
# the account, so environment variables are the safe habit.
API_KEY = os.environ.get("FORTYGUARD_API_KEY")

if not API_KEY:
    print("ERROR: I could not find your API key.")
    print()
    print("This script reads the key from an environment variable called")
    print("FORTYGUARD_API_KEY. Set it first, then run the script again:")
    print()
    print('    Mac/Linux:   export FORTYGUARD_API_KEY="your-key-here"')
    print("    Windows CMD: set FORTYGUARD_API_KEY=your-key-here")
    sys.exit(1)  # stop here; there is no point continuing without a key

SUBMIT_URL = "https://api.fortyguard.com/v1/heatmap"

# The headers travel with every request. "api-key" is how FortyGuard knows
# which account is asking.
HEADERS = {
    "api-key": API_KEY,
    "Content-Type": "application/json",
}

# The area of interest: a rectangle (polygon) in Oswego County, NY.
# Coordinates are [longitude, latitude] pairs, and the last point repeats
# the first one to "close" the shape.
PAYLOAD = {
    "polygon_aoi": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "properties": {},
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [[
                        [-76.55, 43.40],
                        [-76.50, 43.40],
                        [-76.50, 43.45],
                        [-76.55, 43.45],
                        [-76.55, 43.40],
                    ]],
                },
            }
        ],
    },
    "date_time": {
        "start_date": "2024-07-15",
        "start_time": "14:00",
        "filter_type": 1,  # 1 = a single point in time (not a range)
    },
    "granularity": 100,  # tile size in meters
}

# Polling settings: check the status every 5 seconds, at most 120 times
# (so at most 10 minutes before giving up).
POLL_INTERVAL_SECONDS = 5
POLL_MAX_ATTEMPTS = 120


# ----------------------------------------------------------------------------
# Step 1: submit the heatmap request
# ----------------------------------------------------------------------------

def submit_heatmap():
    """Send the polygon to the API and return the activity_id it gives back."""
    print("Submitting heatmap request...")
    response = requests.post(SUBMIT_URL, headers=HEADERS, json=PAYLOAD)

    # A 400 from this API usually means OUT_OF_COVERAGE: the area we asked
    # about is outside the region FortyGuard currently has data for.
    if response.status_code == 400:
        print("The API rejected the request (400 Bad Request).")
        print(response.text)
        if "OUT_OF_COVERAGE" in response.text:
            print()
            print("This area is outside FortyGuard's current coverage.")
            print("Try a different location - covered areas in the US include")
            print("parts of New York State, like this Oswego County example.")
        sys.exit(1)

    # Any other non-200 status is unexpected, so show it and stop.
    if response.status_code != 200:
        print(f"Unexpected response: {response.status_code}")
        print(response.text)
        sys.exit(1)

    # The response JSON looks like:
    #   {"error": False, "status_code": 200,
    #    "message": "Heatmap Submitted Successfully",
    #    "data": {"activity_id": "..."}}
    activity_id = response.json()["data"]["activity_id"]
    print(f"Submitted. Activity ID: {activity_id}")
    return activity_id


# ----------------------------------------------------------------------------
# Step 2: poll until the task is done
# ----------------------------------------------------------------------------

def wait_for_result(activity_id):
    """Poll the status endpoint until the task completes, then return the data."""
    status_url = f"https://api.fortyguard.com/v1/status/{activity_id}"

    for attempt in range(POLL_MAX_ATTEMPTS):
        response = requests.get(status_url, headers=HEADERS)
        status_data = response.json()["data"]
        status = status_data["status"].lower()

        if status in ("completed", "succeeded"):
            print("Done!")
            return status_data
        elif status in ("failed", "error"):
            print(f"The task failed. Activity ID: {activity_id}")
            sys.exit(1)
        else:
            # Still "Processing" - wait a bit and check again.
            print("Processing")
            time.sleep(POLL_INTERVAL_SECONDS)

    # The for-loop finished without ever completing.
    print(f"Gave up after {POLL_MAX_ATTEMPTS} checks. Activity ID: {activity_id}")
    sys.exit(1)


# ----------------------------------------------------------------------------
# Step 3: save the result as JSON
# ----------------------------------------------------------------------------

def save_result(status_data, filename="sample_output.json"):
    """Write the result to a JSON file so it can be reused without re-calling
    the API (completed calls cost credits, so saving the output matters)."""
    with open(filename, "w") as f:
        json.dump(status_data, f, indent=2)
    print(f"Saved result to {filename}")


# ----------------------------------------------------------------------------
# Step 4: draw the temperature map
# ----------------------------------------------------------------------------

def make_chart(filename="sample_output.json", chart_file="chart.png"):
    """Read the saved JSON and draw each tile as a colored polygon.

    matplotlib is only needed for this step, so it is imported here instead
    of at the top - the API part of the script works without it.
    """
    import matplotlib
    matplotlib.use("Agg")  # render to a file, no pop-up window needed
    import matplotlib.pyplot as plt
    from matplotlib.patches import Polygon as MplPolygon
    from matplotlib.collections import PatchCollection

    with open(filename) as f:
        data = json.load(f)

    features = data["result"]["map_data"]["features"]

    # One matplotlib polygon per tile, keeping track of each tile's
    # average temperature so we can color by it.
    patches = []
    temps = []
    for feature in features:
        ring = feature["geometry"]["coordinates"][0]
        patches.append(MplPolygon(ring, closed=True))
        temps.append(feature["properties"]["average_temperature"])

    fig, ax = plt.subplots(figsize=(10, 4.2))

    # RdYlBu_r = red (hot) to blue (cold). The trailing _r reverses the
    # colormap so red means warm, which reads more naturally.
    collection = PatchCollection(
        patches, cmap="RdYlBu_r", edgecolors="white", linewidths=0.4
    )
    collection.set_array(temps)  # the values the colors represent
    ax.add_collection(collection)
    ax.autoscale_view()
    ax.set_aspect("equal", adjustable="box")  # keep geography undistorted

    cbar = fig.colorbar(collection, ax=ax, pad=0.02)
    cbar.set_label("°C", fontsize=11)

    ax.set_title("Oswego County, NY - July 15 2024, 2pm", fontsize=13, pad=12)
    ax.set_xlabel("Longitude")
    ax.set_ylabel("Latitude")
    ax.ticklabel_format(useOffset=False, style="plain")
    ax.margins(0.05)
    fig.tight_layout()
    fig.savefig(chart_file, dpi=150)
    print(f"Saved chart to {chart_file}")


# ----------------------------------------------------------------------------
# Main: run the steps in order
# ----------------------------------------------------------------------------

if __name__ == "__main__":
    activity_id = submit_heatmap()
    result = wait_for_result(activity_id)
    save_result(result)
    make_chart()
