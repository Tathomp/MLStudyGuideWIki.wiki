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
