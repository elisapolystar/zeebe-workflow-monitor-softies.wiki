### About
The consumer uses the IBM sarama package that can be found from https://github.com/IBM/sarama and https://pkg.go.dev/github.com/IBM/sarama#section-readme. 

The consumer is used to read messages received from kafka. In this case we have multiple topics. A broker address and the kafka topics we want to subscribe to are defined. We create a partition consumer for every topic and the partition consumers are stored in a map. An infinite loop listens to all the topics in the map and passes incoming messages from topics to a channel called `messageChannel`. The channel is used for storing and reading the messages from the topics and is received as a parameter in the `Consume()` function. The `Consume()` function is called as a go-routine in the `main` function in the server.go file. The `messageChannel` is also defined in the server.go file and then passed to the `Consume()` function as a parameter when it is called.

The messages put to the channel in the `Consume()` function are read in the `listenTmChannel()` function in the server.go file. The `listenTmChannel()` function reads messages from the channel, checks the topic the message came from and creates a struct of the message of corresponding type. The type of the struct can be judged from the topic. The structs are then saved to the database. 

### The Consumer.go file
```go
package main

import (
	"fmt"
	"os"
	"os/signal"
	"time"

	"github.com/IBM/sarama"
)

// Subscribe to wanted kafka topics, listen to messages from these topics and pass the messages under their topics to a channel
func Consume(messageChannel chan<- topicMessagePair) {

	// Define the Kafka broker address and topic we want to subscribe to
	brokers := []string{broker}
	topics := []string{zeebe,
		zeebe_deployment,
		zeebe_deploy_distribution,
		zeebe_error,
		zeebe_incident,
		zeebe_job_batch,
		zeebe_job,
		zeebe_message,
		zeebe_message_subscription,
		zeebe_message_subscription_start_event,
		zeebe_process,
		zeebe_process_event,
		zeebe_process_instance,
		zeebe_process_instance_result,
		zeebe_process_message_subscription,
		zeebe_timer,
		zeebe_variable}

	// Configure the Kafka consumer
	config := sarama.NewConfig()
	config.Consumer.Return.Errors = true

	// Create a Kafka consumer
	consumer, err := sarama.NewConsumer(brokers, config)
	if err != nil {
		fmt.Printf("Error creating Kafka consumer: %v\n", err)
		return
	}

	defer func() {
		if err := consumer.Close(); err != nil {
			fmt.Printf("Error closing Kafka consumer: %v\n", err)
		}
	}()

	// Set up a signal channel to handle termination
	signals := make(chan os.Signal, 1)
	signal.Notify(signals, os.Interrupt)

	// Create a map to store partition consumers for each topic, topic is the key and the partition consumer is the value
	partitionConsumers := make(map[string]sarama.PartitionConsumer)

	// Subscribe to each topic declared in the topics list
	for _, topic := range topics {

		// Create a partition consumer for a specific topic
		partitionConsumer, err := consumer.ConsumePartition(topic, 0, sarama.OffsetOldest)
		if err != nil {
			fmt.Printf("Error subscribing to topic %s: %v\n", topic, err)
			return
		}
		defer func(topic string) {
			if err := partitionConsumers[topic].Close(); err != nil {
				fmt.Printf("Error closing partition consumer for topic %s: %v\n", topic, err)
			}
		}(topic)

		// Add the partition consumer of a specific topic to the map with the corresponding topic as the key
		partitionConsumers[topic] = partitionConsumer
		fmt.Printf("Subscribed to topic: %s\n", topic)
	}

	// Infinite loop that listens to all the topics in the partitionConsumers map
	// If we get a message, the message and the topic are passed to the channel
	for {
		select {
		case <-signals:
			fmt.Println("Received termination signal. Closing consumer.")
			return
		default:
			for topic, partitionConsumer := range partitionConsumers {
				select {
				// Receive a message from some of the partition consumers
				case msg := <-partitionConsumer.Messages():
					// Put the received message and the topic to the channel
					messageChannel <- topicMessagePair{topic, msg.Value}

				case err := <-partitionConsumer.Errors():
					fmt.Printf("Error consuming message from topic %s: %v\n", topic, err)
				default:
					continue
				}
			}
		}

		// Pause for 0.1 seconds to save cpu usage
		time.Sleep(100 * time.Millisecond)
	}
}

 ```
### Call for the Consume function in the server.go file
```go
func main() {

	fmt.Println("Backend started!")
	// Create a channel where messages from the consumer will be put and read from
	messageChannel = make(chan topicMessagePair)
	go Consume(messageChannel)
	go listenTmChannel()
	setupRoutes()
	//Start server and listen port 8000
	http.ListenAndServe(":8001", nil)

}
```
### Declaration and details of the messageChannel
```go
// Contains the message from kafka and the topic the message came from
type topicMessagePair struct {
	Topic   string
	Message []byte
}

// Channel that stores topic and message pairs received from kafka
var messageChannel chan topicMessagePair
```