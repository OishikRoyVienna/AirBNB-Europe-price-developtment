# Europe's Most Expensive Airbnb Cities – Big Data Analytics

Team: Oishik Roy, Filip Lazarevic

## Run

1. Start MongoDB: `docker compose up -d`
2. Install packages: `pip install -r requirements.txt` (Spark needs Java 17 or newer)
3. Open `Airbnb_Europe_Delivery2.ipynb` and run all cells.

The first run downloads about 250 MB of Inside Airbnb data into `data/raw/` (cached afterwards).
A different MongoDB can be used with the environment variable `MONGO_URI`.

## Structure

| Path | Content |
|---|---|
| `Airbnb_Europe_Delivery2.ipynb` | notebook: data source, storage, analysis and output layer |
| `data/raw/` | downloaded Inside Airbnb files (not committed) |
| `output/` | saved charts |
| `docker-compose.yml` | MongoDB container |
