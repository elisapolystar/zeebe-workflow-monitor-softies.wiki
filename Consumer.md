The consumer uses the IBM sarama package that can be found from https://github.com/IBM/sarama and https://pkg.go.dev/github.com/IBM/sarama#section-readme. 

The consumer is used to read messages received from kafka. In this case we have multiple topics. A broker address and the kafka topics we want to subscribe to are defined. We create a partition consumer for every topic and the partition consumers are stored in a map. An infinite loop listens to all the topics in the map and passes incoming messages from topics to a channel called messageChannel. The channel is used for storing and reading the messages from the topics and is received as a parameter in the Consume() function. The Consume() function is called as a go-routine in the main function in the server.go file. The messageChannel is also defined in the server.go file and then passed to the Consume() function as a parameter when it is called.

The messages put to the channel in the Consume() function are read in the listenTmChannel() function in the server.go file. The listenTmChannel() function reads messages from the channel, checks the topic the message came from and creates a struct of the message of corresponding type. The type of the struct can be judged from the topic. The structs are then saved to the database. 

`// Infinite loop that listens to all the topics in the partitionConsumers map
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
	}`


