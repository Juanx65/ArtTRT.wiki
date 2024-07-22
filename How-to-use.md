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
./onnx_transform.py --weights <path to your own weights> --input_shape B C H W
```

## Model Optimization

First, you need to give the `build_trt.py` file execution permissions like this:

```sh
$ chmod +x build_trt.py
```

Then, inside the `env` environment created during the repository set up, you can execute the script to optimize your `.onnx` model into an optimized plan `.engine` as follows: 

```sh
./build_trt.py --weights weights/best.onnx  --fp32 --input_shape B C H W --engine_name best_fp32.engine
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




