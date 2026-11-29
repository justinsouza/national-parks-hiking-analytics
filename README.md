## The Why Behind This Project

Growing up in Santa Barbara, California, I've always felt lucky to call home a place surrounded by mountains, beaches, and beautiful hiking trails. Some of my favorite memories involve being outdoors, exploring new places, and taking in the views. I've always loved being out in nature, away from everything for a little while.

For as long as I can remember, I've wanted to travel across the country and explore our national parks. There's so much out there that I haven't seen yet, and the thought of hiking through places like Yosemite, Yellowstone, and Denali has always excited me.

One day, while looking into different national parks and dreaming about future trips, I started researching hikes I'd want to do. Before I knew it, I had spent hours looking through trails, comparing distances, elevation gains, difficulty levels, and reviews. So many incredible places to explore, and I wanted to find the hikes that would make those trips especially memorable.

That's when I had an idea: **what if I could use data to help plan these adventures?**

As I've been learning Python and exploring my interest in data analytics, I've realized how much I enjoy taking a question and using data to answer it. I wanted to build something that wasn't just another practice project, but something that meant something to me.

So I decided to combine my love for the outdoors with my growing passion for data analytics. I explored hiking data from five national parks, used Python to narrow down trails based on my preferences, and built an interactive Power BI dashboard to compare the hikes and their locations.

What started as a little daydreaming about places I hope to visit turned into an opportunity to learn new skills, challenge myself, and create something I'm genuinely excited about.

I haven't had the chance to explore all these parks yet, but that's part of what makes this project special to me. **These aren't just ten rows in a dataset. They're ten adventures I hope to experience someday.**

## Interactive Power BI Dashboard

After analyzing the hiking data in Python, I wanted to create something that would let me explore and compare the trails visually. I used Power BI to build an interactive dashboard featuring 10 selected hikes across five national parks.

The dashboard includes two pages:

- **Trail Comparison:** Compare hiking distances, elevation gains, difficulty levels, ratings, and reviews.
- **National Parks Hiking Explorer:** Explore trail locations on an interactive satellite map, with filters for national park and difficulty level.

You can select different parks, compare individual hikes, and hover over map markers to see more information about each trail.

### [Explore My Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiN2UwY2YyNzEtM2IxMC00Yjg3LTkxNDQtNTcxYjA1YWU3ZGRhIiwidCI6Ijc0NmQzZTAxLTlkMGYtNDIxOC05ZjQ0LWFhMWY5MzZlZWI2YyJ9)

### Trail Comparison Dashboard
![Trail Comparison Dashboard](trail_comparisons.png)

### National Parks Hiking Map
![National Parks Hiking Map](hiking_map.png)

Note: The map markers represent approximate trail locations from the AllTrails dataset, not verified trailheads or complete hiking routes.

## How I Analyzed the Data

I started with a dataset of 3,313 hiking trails and focused on five national parks: Yosemite, Yellowstone, Denali, Rocky Mountain, and Great Smoky Mountains.

I wanted to find hikes that would be challenging but still realistic for me, so I narrowed down the options using a few personal preferences:

- **Distance:** 10 miles or less
- **Elevation gain:** Between 500 and 1,000 meters
- **Difficulty:** 3 (Moderate) or 5 (Hard)

Using Python and pandas, I explored the data, compared trail characteristics, and selected two hikes from each park: one moderate and one hard.

I then used Power BI to build an interactive dashboard to compare the 10 selected hikes and explore their approximate locations on a map.

## Key Findings

After narrowing down 3,313 hiking trails to 10 hikes across five national parks, I compared the trails by distance, elevation gain, difficulty, ratings, and reviews.

A few things stood out to me:

- **Difficulty isn't just about distance.** Looking at elevation gain alongside distance helped me better understand how challenging each hike might be.
- **Ratings don't tell the whole story.** I found it useful to compare average ratings with the number of reviews, rather than relying on ratings alone.
- **Having options matters.** Selecting one moderate and one hard hike from each park gave me some flexibility depending on how challenging I want each trip to be.

My biggest takeaway was that there's no single "best" hike. It really depends on what you're looking for, which is why I wanted to create a dashboard that makes it easy to compare trails based on personal preferences.

## Tools & Technologies

- **Python:** Data exploration, cleaning, filtering, and analysis
- **pandas:** Working with hiking trail data and comparing trail characteristics
- **GeoPandas:** Working with geographic data and trail locations
- **Matplotlib:** Creating data visualizations
- **Power BI:** Building an interactive dashboard with charts, a map, and filters
- **JupyterLab:** Writing, testing, and documenting Python code
- **GitHub:** Sharing my analysis, code, and final results

## Python Analysis

For anyone interested in the technical side of this project, I've included my Jupyter notebook with the Python code used to explore the dataset, filter the trails, and work with geographic data.

**[View My Python Analysis](National_Parks_Analytics_Fixed.ipynb)**
