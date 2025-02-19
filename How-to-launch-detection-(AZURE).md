# Pre-requisites: 
* Make sure you already have all tiles to be detected. If so, download them into this folder: 

```
/home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset
```

such as having this path : /home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset/tiles/

Note that inside this tiles folder, there should only be images like: x_y.jpeg not structured folder like: z/x/y.jpeg

If you have this structured folder, you still have to convert them to the correct format, you can find the script in :

``
 /home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset/reorganize-xyz-tiles.py
``

Make sure to change the input/output in this script.

Now that you are sure that you have the correct dataset, you will have to dispatch them into batches now, for that we can launch detection in many machines.

TODO: put the script to dispatch batches

now that you have all batches that have been dispatched, normally you should have this:

``
/home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset/batch1
/home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset/batch2
/home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/dataset/batch3 ...
``

You now have all the batches, so we can process to detection.

To do so, go to this folder:

``
/home/azureuser/cloudfiles/code/test-gpu-onitsiky/yolo-model/prediction-v1.py
``

If you want to run multiclass detection:

Uncomment the first class_mapping

``
  # Class mapping (adjust according to your model)
    '''class_mapping = {
        0: 'line',
        1: 'pathway',
        2: 'roof_tuiles',
        3: 'roof_beton',
        4: 'sidewalk',
        5: 'roof_ardoise',
        6: 'solar_panel',
        7: 'pool',
        8: 'roof_autres',
        9: 'parking',
        10: 'green_space'
    }'''
    class_mapping = {
        0: 'tree'
    }
``

and change the model :

```
  # Load YOLOv8 model with segmentation
    model = YOLO("best-weight-prediction/best-multiclass.pt")
```

and dont forget to change the output where all annotations should be:

```
 # Output directory for annotations
    output_dir = "runs/output/"
    os.makedirs(output_dir, exist_ok=True)
```

and dont forget to change the folder notamment les batches:

``
 # Perform prediction
    results = model.predict(
        source=f"dataset/batches/first-batch/{folder_name}",  # Path to input images
        show_conf=True,  # Displays the confidence score for each detection
        save=True,       # Save visual results
        device=0
    )
``

``
  main_folder_path = "dataset/batches/first-batch/"
``

Post-processing: 
Do not forget to change input and output
* Gather annotations into a json annotation (it's in the test-gpu-onitsiky/yolo-model/runs/yolo-post-processing folders): (https://github.com/b-partners/yolo-post-processing/blob/main/replace_false_positive.py)
* run the main-prediction-tunning-tolerance.py script in the yolo-post-processing folder for geometrization
* enter preprocessing folder and run generator.py to generate annotation geojson 