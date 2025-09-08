# Kafka .NET Producer & Consumer

This repository contains sample .NET applications for producing and consuming messages with Apache Kafka using the Confluent.Kafka library.

## Structure
- `producer/`: .NET project for producing messages to Kafka topics.
- `consumer/`: .NET project for consuming messages from Kafka topics.

## Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Apache Kafka](https://kafka.apache.org/) cluster (local or remote)
- Confluent Kafka .NET client (already included via NuGet)

## Usage

### Producer
1. Navigate to the `producer` directory:
   ```powershell
   cd producer
   ```
2. Build the project:
   ```powershell
   dotnet build
   ```
3. Run the producer:
   ```powershell
   dotnet run
   ```

### Consumer
1. Navigate to the `consumer` directory:
   ```powershell
   cd consumer
   ```
2. Build the project:
   ```powershell
   dotnet build
   ```
3. Run the consumer:
   ```powershell
   dotnet run
   ```

## Results

![alt text](image.png)

## Configuration
- Kafka cluster and topic details can be configured in the respective `.cs` files or via external config files if implemented.
- API keys and cluster configuration samples are provided in `api-key.txt` and `cluster_config.txt`.

## Why Streaming and Async processing
The streaming nature of these applications allows them to be more robust. 
The system can be scaled up or down by adding additional message consumers. 
Portions of the system can even be taken offline without an immediate impact on the users. 
And new features can be added quickly by stitching together data from a variety of events already flowing through the system.

## License
This project is for educational purposes.
