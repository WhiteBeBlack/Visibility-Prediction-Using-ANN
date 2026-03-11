# Visibility Forecasting using GRU

This project predicts airport visibility using a GRU (Gated Recurrent Unit) deep learning model.

## Dataset
METAR weather data for station VIDP.

## Features
- Wind speed
- Wind direction
- Temperature
- Dew point
- Humidity
- Pressure
- Weather conditions
- Cloud conditions

## Model
GRU neural network built with TensorFlow/Keras.

## Results
Model predicts visibility up to 8 steps ahead.

## Run

Install dependencies:

pip install -r requirements.txt

Run model:

python train_model.py