# Mapping
Sample sequences can be downloaded [here](https://github.com/y9miao/volumetric-semantically-consistent-3D-panoptic-mapping/wiki/Datasets).
## SceneNN Sequence 206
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
bash scripts/consistent_panoptic_mapping.sh  206 parent-path-to-sequence-206 path-to-result-folder path-to-intermediate-results num-available-thread log-to-output 1
```

# Evaluation
