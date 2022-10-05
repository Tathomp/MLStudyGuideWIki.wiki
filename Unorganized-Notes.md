Reducing Loss
Derivative of (y-y’)^2 gives us 
Gradient Descent
THe process of iterating closer and closer to a local minimum
Learn rate determines step size
Convex functions have just one minimum
Most ML problems are not convex

You can compute a gradient over the entire data set but it’s not needed
A smaller sample works well enough
Stochastic gradient descent - one example at a time
Mini-Batch Gradient Descent - batches of 10-100
	Loss and gradients are averaged over the batch
Hyperparameters - the knobs we use to fine tune a model
Learning rate, batch size, mini-batch size, epochs
There is a Goldilocks learning rate for every regression problem
If the gradient of the loss function is small, you can use a larger learning rate
The ideal learning rate in one-dimension is 1/f(x)^n
The idea learning rate of 2 or more dimensions is the inverse of the Hessian ( a matrix of second partial derivatives)


Process for building the Model
-Import the essentials libraries
-Clean the data
-build_model
-train_model


Examining the graph of the model
- if the curve of the RMSE (or other loss functions?) doesn't even out 
- Spiking probably means to high of a learning rate

Ways to fine tune

-Change hyperparameters
* Training loss should steadily decrease, steeply at first, and then more slowly until the slope of the curve reaches or approaches zero.
* If the training loss does not converge, train for more epochs.
* If the training loss decreases too slowly, increase the learning rate. Note that setting the learning rate too high may also prevent training loss from converging.
* If the training loss varies wildly (that is, the training loss jumps around), decrease the learning rate.
* Lowering the learning rate while increasing the number of epochs or the batch size is often a good combination.
* Setting the batch size to a very small batch number can also cause instability. First, try large batch size values. Then, decrease the batch size until you see degradation.
* For real-world datasets consisting of a very large number of examples, the entire dataset might not fit into memory. In such cases, you'll need to reduce the batch size to enable a batch to fit into memory.