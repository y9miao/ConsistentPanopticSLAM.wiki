Sample sequences can be downloaded [here](https://github.com/y9miao/volumetric-semantically-consistent-3D-panoptic-mapping/wiki/Datasets).
## SceneNN Sequence 206
<img src="https://github.com/y9miao/volumetric-semantically-consistent-3D-panoptic-mapping/blob/main/images/sequence206_semantics.png" width=300>  


Firstly launch the panoptic segmentation server:
```
conda activate robot-scene-recon
cd volumetric-semantically-consistent-3D-panoptic-mapping/scripts/semantics/rp_server
python launch_detectron_server.py
```

Then launch the mapping script. Note that for each frame, the panoptic-geometric segmentation takes majority of runtime and the segmentation results can be saved in path-to-intermediate-results so that we don't need to run panoptic-geometric segmentation every experiment.
```
source volumetric-semantically-consistent-3D-panoptic-mapping/mapping_ros_ws/devel/setup.bash
cd volumetric-semantically-consistent-3D-panoptic-mapping
bash scripts/consistent_panoptic_mapping.sh  206 parent-path-to-sequence-206 path-to-initial-result-folder path-to-intermediate-results num-available-thread log-to-output 1
```
Note in path-to-initial-result-folder/, meshes with color encoded in instnace, semantic and super-point labels are generated; in path-to-initial-result-folder/log/, "gms_py_test.INFO" contains information of mapping process, "gms_py_test.ERROR" contains information of instnaces and super-points; "LabelInitialGuess.txt" contains initial guess regarding to supe-points' semantic and instanc labels; "ConfidenceMap.txt" contains information of edges in super-point graph.

Evaluation on result of initial guess.
```
bash scripts/evaluation/GeoSemEvalShellPano.sh 206 path-to-initial-result-folder path-to-sequence-206 1 CoCoPano 
```

Apply semantic regularization and instance segmentation refinement in a post-processing manner.
```
bash scripts/post_refinement.sh 206 path-to-refined-result-folder path-to-initial-result-folder
```
Evaluate the refined results.
```
bash scripts/evaluation/GeoSemEvalShellSegGraph.sh 206 path-to-refined-result-folder path-to-sequence-206 1 CoCoPano path-to-initial-result-folder
```
After evaluation code is run, the numbers of metrics(mAP, true positive instance, panoptic quality and chamfer distance) will be generated in path-to-initial-result-folder and path-to-refined-result-folder.

