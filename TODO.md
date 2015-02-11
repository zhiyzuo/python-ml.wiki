# python-ml TODO

___

*Note: Refer to [PEP8](https://www.python.org/dev/peps/pep-0008/) for naming conventions.*

## Package Directory:

This means file organization and choice of algorithms to include.

Present: classifiers; clustering; helpers; graph.

___

## Data Structure: 

See [data.py](https://github.com/zhiyzuo/python-ml/blob/master/pyml/data.py) for more details.

(Make use of [Numpy](http://www.numpy.org/) and [Scipy](http://scipy.org/) for basic types)

* **Feature**

    Feature class to represent feature space: matrix.

* **Target**

    Target class to represent class variables: vector.

___

## Helper Functions
    
See [utils](https://github.com/zhiyzuo/python-ml/tree/master/pyml/utils) for more details. 

(Previously called helper)

* **Data Preprocessing**

    See [preprocessing.py](https://github.com/zhiyzuo/python-ml/blob/master/pyml/helpers/preprocessing.py). This includes missing value handling, data standardization/normalization, etc.

* **Error Class**

    See [exceptions.py](https://github.com/zhiyzuo/python-ml/blob/master/pyml/helpers/exceptions.py). Error class defines all the Error types that can be raised.

___

## Examples

Test files should be using the following code:

    if __name__ == "__main__":
    # here goes test codes

