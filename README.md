# GCP Data Platform

An end-to-end data engineering project built using
Google Cloud Platform.

## Architecture

The project follows the Medallion Architecture:

- Bronze: Raw data
- Silver: Cleaned and transformed data
- Gold: Business-ready data

## Project Structure

- generator/: Data generation
- sql/: BigQuery SQL transformations
- pipeline/: Data processing pipelines
- connector/: External data connectors
- app/: Application layer
- benchmark/: Performance benchmarking
- config/: Configuration files

## GCP Services

- Google BigQuery
- Google Cloud Pub/Sub
- Vertex AI

## Data Region

asia-south1 (Mumbai)