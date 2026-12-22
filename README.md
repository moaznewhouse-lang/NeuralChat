# NeuralChat is a simple chatbot

written entirely in Python. I decided to write a neural net to generate responses, rather than use one of the many available APIs, or load a pre-trained net. All weights are therefore randomly initialized, and the net is trained on various publicly available datasets plus some hand-written samples. 

With about 3 million weights, it's small enough to train reasonably quickly on my local machine, but large enough to pick up many common word sequences and be able to "guess" the next word or so. 

Users can create as many separate conversations as they like, send and receive messages, and return to previous ones. Since all data is stored using SQLite on their local disk, there are no issues re-opening a conversation under a different name, or deleting it. 

There is also a built-in means of adding further training samples. A user can enter any number of prompt and response strings, add these to the relevant table, and re-train the net. 

All the heavy lifting is done in Python; Flask provides a basic web server, with SQLite for storing conversations and training data. The rest of the page is plain HTML, CSS and JS. 

So in summary this demonstrates most of the key aspects involved in creating such a program: collecting appropriate data, constructing a suitable set of nets, training and producing a response, word by word.
