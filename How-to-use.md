# Contents

1. [TensorRT Optimization](#tensorrt-optimization)
   1. [Model Conversion](#model-conversion)
   1. [Model Optimization](#model-optimization)
2. [Benchmarking](#benchmarking)
   1. [Main](#main)

# TensorRT Optimization

## Model Conversion

First, you need to give the `onnx_transform.py` file execution permissions like this:

```sh
$ chmod +x onnx_transform.py
```

Then, inside the `env` environment created during the repository set up, you can execute the script to transform the pretrained weights from .pt or .pth to ONNX format as follows:

```sh
./onnx_transform.py --weights weights/best.pth --pretrained --network mobilenet --input_shape B C H W
```

Note:

* Here, we use the input shape B C H W, where:
    - B denotes the batch size; you can use -1 for dynamic batch size.
    - C denotes the number of channels of the input image.
    - H denotes the input image height.
    - W denotes the input image width.
* Here, `--network` indicates that we are downloading the weights from `torch.hub.load`. We can use MobileNetV2 (as mobilenet) and any ResNet (as resnet50, resnet152, etc.). We only specify the `--weights weights/best.pth` value to indicate where to save the `.onnx` model later.

To transform your own weights, you can use:

```sh
$ ./onnx_transform.py --weights <path to your own weights> --input_shape B C H W
```

## Model Optimization

First, you need to give the `build_trt.py` file execution permissions like this:

```sh
$ chmod +x build_trt.py
```

Then, inside the `env` environment created during the repository set up, you can execute the script to optimize your `.onnx` model into an optimized plan `.engine` as follows: 

```sh
$ ./build_trt.py --weights weights/best.onnx  --fp32 --input_shape B C H W --engine_name best_fp32.engine
```

Note:

* Here, we use the input shape B C H W, where:
    - B denotes the batch size; you can use -1 for dynamic batch size.
    - C denotes the number of channels of the input image.
    - H denotes the input image height.
    - W denotes the input image width.
* The input shape must match the input shape of the ONNX model.
* `--fp32` indicates the precision of the model parameters; you can use `--fp32`, `--fp16`, or `--int8`.
* `--engine_name` indicates the name of the optimized model. It will be saved in the same folder as the ONNX model you indicate in `--weights`, but with the `--engine_name` name.

# Benchmarking

## main

The code shown in the `experiments/main` folder of the ArtTRT repository evaluates image classification using the ImageNet-1k dataset with models such as MobileNetV2 and various types of ResNet.

First, you need to give the `experiments/main/main.py` file execution permissions like this:

```sh
$ chmod +x experiments/main/main.py
```

Then, inside the `env` environment created during the repository set up, you can do the following:


### Validation

To validate the models with a validation set of the ImageNet-1k dataset:

#### Base model

For example, to validate the base model of the MobileNetV2 with a batch size of one

```sh
$ experiments/main/main.py -v --batch_size 1 --dataset datasets/dataset_val/val --network mobilenet
```

#### TensorRT engine

For example, to validate the TensorRT engine of the MobileNetV2 with a batch size of one

```sh
$ experiments/main/main.py -v --batch_size 1 --dataset datasets/dataset_val/val --network mobilenet -trt --engine weights/best_fp32.engine --model_version TRT_fp32
```

This evaluation will output information as follows

|  Model          | inf/s +-95% | Latency (ms) +-95%|size (MB)  | accuracy (Prec@1) (%)|accuracy (Prec@5) (%)| #layers | #parameters|
|-----------------|-------------|-----------------------|-----------|----------------------|---------------------|---------|------------|
| TRT_inr8        |  1.395,0  +304,8 -453,9 |   0.7 / 4.5     +0.2 -0.2 |  6.0       | 71.45                | 90.34               | 57      | 3469760    |

Where:

- **Model:** The name of the model being evaluated.
- **Throughput (inf/s ±95%):** The number of inferences per second with a 95% confidence interval.
- **Latency (ms ±95%):** The average and maximum latency in milliseconds with a 95% confidence interval.
- **Size (MB):** The size of the model in megabytes.
- **Accuracy (Prec@1) (%):** The top-1 accuracy of the model, which indicates the percentage of times the top prediction matches the ground truth.
- **Accuracy (Prec@5) (%):** The top-5 accuracy of the model, which indicates the percentage of times the correct label is within the top five predictions.
- **Number of layers (#layers):** The total number of layers in the model.
- **Number of parameters (#parameters):** The total number of parameters in the model.


### Compare a TensorRT engine with its base model

Based on the explanation in this [paper](https://ieeexplore.ieee.org/document/10074837), it is stated that 'During the inference, we feed models with four-dimension Pytorch tensors which can be thought of as four-dimension arrays filled with random numbers from a uniform distribution on the interval [0, 1). (...) In the ideal condition, we want the absolute differences between outputs from each PyTorch model and its TensorRT engine to be as minimal as possible. We copy the output Tensors from GPU to CPU and then convert them into NumPy arrays. We apply a NumPy function, `numpy.isclose()`, to compare the output NumPy arrays. The input parameters for this function include two arrays to compare, relative tolerance, and absolute tolerance. The relative difference (rtol * abs(array2)) and the absolute difference (atol) are added together to compare against the absolute difference between array1 and array2. In our experiment, we set the relative tolerance (rtol) to 0.0001 and use the default absolute tolerance (atol): 1e-8. The function `numpy.isclose()` returns a boolean array where two arrays are element-wise equal within a tolerance. We report the percentage of non-equal elements by dividing the number of non-equal elements by the size of the array.'

The result of this experiment, showing the 'equal elements' instead of the 'non-equal elements', can be obtained using this command for a relative tolerance of 1e-3, a batch size of one, and comparing the base model with the TensorRT engine fp32."

Feel free to add the specific command if you need to include it in the text.

```sh
$ experiments/main/main.py -trt --compare --batch_size 1 --network mobilenet -rtol=1e-3 --engine weights/best_fp32.engine
``

Note:

* In these experiments, we use `torch.isclose` instead of `numpy.isclose`, but they perform the same function.
* Our results show that the percentage of equal elements is much lower than that reported in the literature.

### Compare the TensorRT fp32, fp16, and int8 optimizations with the base model

Following the same process as in the previous point, to show the percentage of equality between the various optimizations and the base model, you can use the command below. This assumes that the models are saved in `weights/best_fp32.engine`, `weights/best_fp16.engine`, and `weights/best_int8.engine`.

```sh
$ experiments/main/main.py -trt --compare --compare_3 --batch_size 1 --network mobilenet -rtol=1e-3
```

### Compare a TensorRT engine with the base model using a validation dataset

Instead of using random data as input as described in the paper, you can get the percentage of disagreements of the top classes with this the following command:

```sh
$ experiments/main/main.py -trt --compare --val_dataset --batch_size 1 --network mobilenet -rtol=1e-3 --engine weights/best_fp16.engine
``` 
