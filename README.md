# yolov5-face2

对yolov5-face进行修改，5点改为4点，进行装甲板识别的学习

**支持pytorch2.7.0的api**

train.py可以正常训练，修改cfg路径即可，训练同yolov5相同

conver_pt1_2.py 可以对训练好的.pt模型进行优化，训练中断的模型和训练完的模型都可进行优化，.pt模型会变小一点

export.py 参考yolov5-7.0的代码进行修改，并支持了onnx-sim，可自行打开关闭，也支持3或4层的detect的导出

detect_face.py 对这个代码也进行了修改

该项目主要进行装甲板识别的训练的学习，学习如何更改4点模型，修改部分在代码里进行了标注

参考：

[yoloV5-face学习笔记_下载widerface数据集-CSDN博客](https://blog.csdn.net/m0_58348465/article/details/121423964?spm=1001.2014.3001.5506)

[TAber-W/RM_4-points_yolov5: Robomaster 基于yoloface和MobileNet修改的四点模型](https://github.com/TAber-W/RM_4-points_yolov5)