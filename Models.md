TF Keras

Documentation: https://www.tensorflow.org/guide/keras/sequential_model

Useful:
Appropriate for a plain stack of layers where each layer has output tensor

Not Useful:
* Your model has multiple inputs or multiple outputs
* Any layer has multiple inputs or multiple outputs
* You need layer sharing
* You want a non-linear topology


Error Checking
Resource: https://medium.com/human-in-a-machine-world/mae-and-rmse-which-metric-is-better-e60ac3bde13d#:~:text=Conclusion,then%20MAE%20is%20more%20appropriate

Mean squared error
- The average magnitude of the errors in a set of predictions, without considering their direction

- Root mean squared error
- Quadratic scoring rule that also measures the average magnitude of the error
- The errors are squared before averaging, meaning that large errors are more pronounced