# 08.02

## Light Scalability Comparison

### Frame Duration

* All Pipelines

![FrameDurationAll](https://user-images.githubusercontent.com/27753696/182324221-839237d2-7fe3-4c48-ab39-9f599e58fe6d.png)

* Only Deferred

![FrameDurationDeferred](https://user-images.githubusercontent.com/27753696/182324230-3fdc2b32-5170-4d52-a276-cc265353c2ed.png)

* Only Deferred without Default Deferred

![FrameDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182324232-d522c9d3-0fc5-48a8-a376-4f717866122a.png)

* Only Forward

![FrameDurationForward](https://user-images.githubusercontent.com/27753696/182324947-a9ed6bad-cfa2-4b94-b08c-a8309aaab1af.png)

* Only Forward without Default Forward

![FrameDurationForwardNoDefault](https://user-images.githubusercontent.com/27753696/182324236-952e953e-f83e-449f-ab88-1bcf10969727.png)

* Tiled

![FrameDurationTiled](https://user-images.githubusercontent.com/27753696/182326224-5e971275-5d08-4379-a541-5d8bd5f1d028.png)

* Tiled 2.5D Culling

![FrameDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182326228-33ae3b60-408b-4ed1-bbb6-e35ab32f4fa8.png)

* Tiled 2.5D, AABB-based Culling

![FrameDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182326230-2b07fb3f-e751-4e67-856a-b09e026afdcd.png)

* Clustered

![FrameDurationClustered](https://user-images.githubusercontent.com/27753696/182326232-3a8c3d19-5480-410f-8428-f33504749c01.png)

### Light Phase Duration

![LightPhaseDurationDeferred](https://user-images.githubusercontent.com/27753696/182324522-32d9e9c7-00ab-4ae1-8cac-c60539ae7902.png)

* Without Default

![LightPhaseDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182324526-8b0419c6-927b-4e7c-9959-3a3b21620dd6.png)

* Tiled

![LightPhaseDurationTiled](https://user-images.githubusercontent.com/27753696/182326771-eff57ce4-80fc-492e-a3b9-eaf2684d302e.png)

* Tiled 2.5D Culling

![LightPhaseDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182326772-f94247f4-5852-4419-b465-bfd21b4ff5a8.png)

* Tiled 2.5D AABB-based Culling

![LightPhaseDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182326775-de1b96a1-7105-4672-b0f0-9b763dfeb30e.png)

* Clustered

![LightPhaseDurationClustered](https://user-images.githubusercontent.com/27753696/182326760-44dacb09-1968-4724-a833-687a9bddb23c.png)

### Render Color Duration

* All Pipelines

![RenderColorDurationAll](https://user-images.githubusercontent.com/27753696/182325013-52bf1235-5f14-481f-9ceb-2dbb2c4d39de.png)

* Only Deferred

![RenderColorDurationDeferred](https://user-images.githubusercontent.com/27753696/182325017-a7894ad9-7dd4-47de-a36b-bfee5f66a206.png)

* Only Deferred without Default Deferred

![RenderColorDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182325020-4e550b0c-0ecb-4aef-9812-e40ba0537bea.png)

* Only Forward

![RenderColorDurationForward](https://user-images.githubusercontent.com/27753696/182325022-3554b4b0-75f6-4289-91fa-223fc997713b.png)

* Only Forward without Default Forward

![RenderColorDurationForwardNoDefault](https://user-images.githubusercontent.com/27753696/182325091-b608e168-0e2e-4c73-8726-064d9de5c515.png)

* Tiled

![RenderColorDurationTiled](https://user-images.githubusercontent.com/27753696/182327414-518c4070-5a6c-410c-af5f-145ad5e5a786.png)

* Tiled 2.5D Culling

![RenderColorDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182327420-cb94814a-fa4f-4c44-bf24-da4e2f46370c.png)

* Tiled 2.5D AABB-based Culling

![RenderColorDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182327424-67ac06dc-1593-4343-9969-97f82c06be23.png)

* Clustered

![RenderColorDurationClustered](https://user-images.githubusercontent.com/27753696/182327426-53807dda-9e0d-4dc6-958a-a117bdd8107b.png)

### Tile / Cluster Assignment Duration

* All Pipelines

![TileClusterAssignmentDurationAll](https://user-images.githubusercontent.com/27753696/182325374-245913c1-332c-43eb-bf09-cfb647b7f75c.png)

* Only Deferred

![TileClusterAssignmentDurationDeferred](https://user-images.githubusercontent.com/27753696/182325379-8d6db9c6-d353-4c4b-ab42-20e4937d2192.png)

* Only Forward

![TileClusterAssignmentDurationForward](https://user-images.githubusercontent.com/27753696/182325382-87f5f61f-11bf-4fa1-9cb9-e605aff7c4f9.png)

* Tiled

![TileClusterAssignmentDurationTiled](https://user-images.githubusercontent.com/27753696/182327926-1eff58a4-63bb-46cb-bea1-4a266f9d6a7f.png)

* Tiled 2.5D Culling

![TileClusterAssignmentDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182327931-d054f9fe-1332-464d-9b6d-22488917f260.png)

* Tiled 2.5D AABB-based Culling

![TileClusterAssignmentDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182327934-71f061cf-8558-411a-b9e9-1d464b956a04.png)

* Clustered

![TileClusterAssignmentDurationClustered](https://user-images.githubusercontent.com/27753696/182327939-7a5fd3de-a1c4-4fe0-8f24-63be5d1ab84d.png)

## Performance Comparison

### Frame Duration

* All Pipelines

![FrameDurationBarAll](https://user-images.githubusercontent.com/27753696/182502032-511cb068-6300-42d9-a67a-026e86672379.png)

* Deferred

![FrameDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182502035-44a908f3-1a20-475e-948f-b8924ba5fe57.png)

* Deferred without Default

![FrameDurationBarDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182502036-ac5e53f0-8a1a-47c0-b6fb-6df00dad130b.png)

* Forward

![FrameDurationBarForward](https://user-images.githubusercontent.com/27753696/182502037-09d1fe35-f8b9-4883-b7d5-f92c03d1400c.png)

* Forward without Default

![FrameDurationBarForwardNoDefault](https://user-images.githubusercontent.com/27753696/182502038-1aeec47c-9b12-4d1e-bcd0-7655edc53e57.png)

### Light Phase Duration

* All Pipelines (Deferred)

![LightPhaseDurationBarAll](https://user-images.githubusercontent.com/27753696/182503588-4798c4ce-65ff-41fc-b687-a554c3992c11.png)

* Without Default

![LightPhaseDurationBarAllNoDefault](https://user-images.githubusercontent.com/27753696/182503591-1b406154-d747-4223-b478-4a700501c892.png)

* Tiled

![LightPhaseDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503593-ebfb03b0-9597-49e6-8417-2d666829b756.png)

* Clustered

![LightPhaseDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503592-d547d657-10f3-4511-8f00-739442876bc9.png)

### Render Color Duration

* All Pipelines

![RenderColorDurationBarAll](https://user-images.githubusercontent.com/27753696/182503770-e7b2441e-fd8a-4e5d-937c-d2551c6d2f7f.png)

* Deferred

![RenderColorDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182503775-e4dfae38-8732-42ff-a8ab-6341ec0f87e3.png)

* Deferred without Default

![RenderColorDurationBarDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182503777-ad3d8714-52fb-43ba-a475-0c904818d373.png)

* Forward

![RenderColorDurationBarForward](https://user-images.githubusercontent.com/27753696/182503778-a42ee7fc-6787-42a7-b56d-5c31768587cc.png)

* Forward without Default

![RenderColorDurationBarForwardNoDefault](https://user-images.githubusercontent.com/27753696/182503784-f34b49ba-e0a8-4dc3-9298-ebf7cd447a55.png)

* Tiled

![RenderColorDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503785-362d4294-cef3-441c-a1ea-1ed317b52474.png)

* Tiled without Shading

![RenderColorDurationBarTiledNoShading](https://user-images.githubusercontent.com/27753696/182503787-46c2f49a-c2b4-4f6c-9047-973b1adcacaf.png)

* Clustered
![RenderColorDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503773-7bb69780-ea92-4eda-ab15-10e9237b0a8a.png)

### Tile / Cluster Assignment Duration

* All Pipelines

![TileClusterAssignmentDurationBarAll](https://user-images.githubusercontent.com/27753696/182503913-d4a12922-fa92-4a96-b72e-b155cc977650.png)

* Deferred

![TileClusterAssignmentDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182503918-a2908607-fd21-444c-87a0-e2b331959dbe.png)

* Deferred without Shading

![TileClusterAssignmentDurationBarDeferredNoShading](https://user-images.githubusercontent.com/27753696/182503919-2491036f-62ef-44eb-93b4-80b2596a00c9.png)

* Forward

![TileClusterAssignmentDurationBarForward](https://user-images.githubusercontent.com/27753696/182503922-20d72f03-afe4-440f-a3ba-ed8e91946486.png)

* Tiled

![TileClusterAssignmentDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503924-c2e8cb38-052c-4eeb-9bd1-2b265c9496a1.png)

* Clustered

![TileClusterAssignmentDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503916-5dda0805-a25f-428b-8509-2bf4430e797f.png)

# 08.03

## Bandwidth Comparison

### Frame

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Frame</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Forward</td>
            <td>16.333333</td>
            <td>1</td>
            <td>17.333333</td>
            <td>17.666667</td>
            <td>53.666667</td>
            <td>13.666667</td>
        </tr>
        <tr>
            <td>Forward+</td>
            <td>35.333333</td>
            <td>2</td>
            <td>37.333333</td>
            <td>37.333333</td>
            <td>24.333333</td>
            <td>26.666667</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>35.666667</td>
            <td>2</td>
            <td>37.666667</td>
            <td>37.666667</td>
            <td>24.666667</td>
            <td>26.666667</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>38.666667</td>
            <td>2</td>
            <td>40.666667</td>
            <td>41</td>
            <td>18.666667</td>
            <td>29</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>34</td>
            <td>2</td>
            <td>36</td>
            <td>36.333333</td>
            <td>23.333333</td>
            <td>26</td>
        </tr>
        <tr>
            <td>Deferred</td>
            <td>20</td>
            <td>1</td>
            <td>21</td>
            <td>21</td>
            <td>53</td>
            <td>17</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>37</td>
            <td>2</td>
            <td>39</td>
            <td>39</td>
            <td>21</td>
            <td>28</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>36.333333</td>
            <td>2</td>
            <td>38.333333</td>
            <td>39.333333</td>
            <td>20.333333</td>
            <td>27.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>39</td>
            <td>2</td>
            <td>41</td>
            <td>41.666667</td>
            <td>15.666667</td>
            <td>29.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>36.666667</td>
            <td>2</td>
            <td>38.666667</td>
            <td>39</td>
            <td>21</td>
            <td>27.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>36.333333</td>
            <td>2</td>
            <td>38.333333</td>
            <td>39.333333</td>
            <td>21.333333</td>
            <td>27.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>39.666667</td>
            <td>2</td>
            <td>41.666667</td>
            <td>42</td>
            <td>16</td>
            <td>29.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>36.666667</td>
            <td>2</td>
            <td>38.666667</td>
            <td>39.333333</td>
            <td>21.333333</td>
            <td>27.666667</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>36</td>
            <td>2</td>
            <td>38</td>
            <td>38.666667</td>
            <td>20.666667</td>
            <td>28</td>
        </tr>
    </tbody>
</table>

### Geometry Phase

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Geometry Phase</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Deferred</td>
            <td>19.666667</td>
            <td>21.333333</td>
            <td>41</td>
            <td>41.333333</td>
            <td>59.666667</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>19.666667</td>
            <td>21.666667</td>
            <td>41.333333</td>
            <td>42</td>
            <td>60.333333</td>
            <td>43</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>19</td>
            <td>21.666667</td>
            <td>40.666667</td>
            <td>41</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>18.333333</td>
            <td>21</td>
            <td>39.333333</td>
            <td>39.333333</td>
            <td>58.666667</td>
            <td>41.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>18.666667</td>
            <td>21.666667</td>
            <td>40.333333</td>
            <td>41</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>19</td>
            <td>21.666667</td>
            <td>40.666667</td>
            <td>41.333333</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>18.666667</td>
            <td>21.666667</td>
            <td>40.333333</td>
            <td>41</td>
            <td>60.666667</td>
            <td>43</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>18</td>
            <td>21</td>
            <td>39</td>
            <td>39.666667</td>
            <td>58.666667</td>
            <td>41.666667</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>18</td>
            <td>21</td>
            <td>39</td>
            <td>39.666667</td>
            <td>58.666667</td>
            <td>41.666667</td>
        </tr>
    </tbody>
</table>

### Light Phase

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Lighting Phase</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Deferred</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>85</td>
            <td>3.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>3</td>
            <td>0</td>
            <td>3</td>
            <td>4</td>
            <td>94.666667</td>
            <td>4.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>3.333333</td>
            <td>0</td>
            <td>3.333333</td>
            <td>4</td>
            <td>94.333333</td>
            <td>4.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>94.666667</td>
            <td>5.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>95.666667</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>2.333333</td>
            <td>0</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>94.333333</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>93.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>97</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>3</td>
            <td>0</td>
            <td>3</td>
            <td>4</td>
            <td>97</td>
            <td>5</td>
        </tr>
    </tbody>
</table>

### Render Color

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Render Color</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Forward</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>0.666667</td>
            <td>82.666667</td>
            <td>3.333333</td>
        </tr>
        <tr>
            <td>Forward+</td>
            <td>2</td>
            <td>1</td>
            <td>3</td>
            <td>3.666667</td>
            <td>89.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>2.333333</td>
            <td>1</td>
            <td>3.333333</td>
            <td>4</td>
            <td>92.666667</td>
            <td>5.333333</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>3</td>
            <td>2</td>
            <td>5</td>
            <td>5</td>
            <td>91</td>
            <td>7</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>2.666667</td>
            <td>1</td>
            <td>3.666667</td>
            <td>4.666667</td>
            <td>92.666667</td>
            <td>6.333333</td>
        </tr>
    </tbody>
</table>

### Tile / Cluster Assignment

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Tile / Cluster Assignment</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Forward+</td>
            <td>1.333333</td>
            <td>1</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>23.333333</td>
            <td>12</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>1.333333</td>
            <td>1</td>
            <td>2.333333</td>
            <td>2.666667</td>
            <td>26</td>
            <td>11</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>3.666667</td>
            <td>2</td>
            <td>5.666667</td>
            <td>5.666667</td>
            <td>41.666667</td>
            <td>14</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>0</td>
            <td>4</td>
            <td>4</td>
            <td>5</td>
            <td>43</td>
            <td>18</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>2</td>
            <td>24</td>
            <td>12</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>2</td>
            <td>26</td>
            <td>11</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>1</td>
            <td>2</td>
            <td>3</td>
            <td>3</td>
            <td>43</td>
            <td>14</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>95.666667</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>2.333333</td>
            <td>0</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>94.333333</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>93.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>97</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>0.333333</td>
            <td>4</td>
            <td>4.333333</td>
            <td>5</td>
            <td>42.333333</td>
            <td>18</td>
        </tr>
    </tbody>
</table>

# 08.04

## Thin GBuffer

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>DS</td>
<td colspan="3" style="background-color:rgba(127, 127, 127, 0.5); color:white">Depth D24</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Stencil S8</td>
</tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.R G11</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.R B10</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">WS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">WS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Z Sign B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Spec Intensity A8</td>
</tr>
</tbody>
</table>

## Normal without Encoding

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">WS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">WS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">WS Normal.Z B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

### Result

* Forward Clustered Reference

![FCNoEncoding](https://user-images.githubusercontent.com/27753696/182764214-27e5badf-ca60-47e8-9c5c-8f4bc7ce33dc.gif)

* Deferred Clustered without Normal Encoding

![DCNoEncoding](https://user-images.githubusercontent.com/27753696/182764230-ae74a412-5074-4fd5-b22f-873cffdf6fd2.gif)

### Normals

* Forward Clustered Reference

![FCNoEncodingNormal](https://user-images.githubusercontent.com/27753696/182764242-761fcfc8-38bf-46f3-af4a-05fc8b1054a8.gif)

* Deferred Clustered without Normal Encoding

![DCNoEncodingNormal](https://user-images.githubusercontent.com/27753696/182764241-ac31366e-b6d1-4388-951d-44427918e799.gif)

## Baseline Normal Encoding

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Encoded Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Encoded Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Encoded Normal.Z B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 n)
{
    return half4(n.xyz * 0.5 + 0.5, 0.0);
}
```

```c
half3 BaseDecode(half4 enc)
{
    return enc.xyz * 2.0 - 1.0;
}
```

### Result

* Forward Clustered Reference

![FCBaseline](https://user-images.githubusercontent.com/27753696/182770114-836434ca-c06e-40ac-a255-fec98488ef92.gif)

* Deferred Clustered Baseline Normal Encoding

![DCBaseline](https://user-images.githubusercontent.com/27753696/182770108-f95cf35b-bd68-4679-83a0-3dfb5c3c77b5.gif)

### Normals

* Forward Clustered Reference

![FCBaselineNormal](https://user-images.githubusercontent.com/27753696/182770137-91677f66-fa34-4379-bb10-27626d9e0bfa.gif)

* Deferred Clustered Baseline Normal Encoding

![DCBaselineNormal](https://user-images.githubusercontent.com/27753696/182770140-8277ff6a-47f7-4973-8899-a9ae5a3e027b.gif)

## View Space Normal X Y, Z Reconstruction

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">VS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">VS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 vsNormal)
{
    return half4(vsNormal.xy * 0.5 + 0.5, 0.0, 0.0);
}
```

```c
half3 BaseDecode(half2 enc, float4x4 invViewMatrix)
{
    half3 n;
    n.xy = enc.xy * 2.0 - 1.0;
    n.z = sqrt(1.0 - dot(n.xy, n.xy));
    n.z = n.z * !((asuint(n.z) & 0x7fffffff) > 0x7f800000) + FLT_MIN * ((asuint(n.z) & 0x7fffffff) > 0x7f800000);    // prevent nan
    n = normalize(mul(invViewMatrix, float4(n, 0.0))).xyz;
    return n;
}
```

### Result

* Forward Clustered Reference

![FCViewSpaceNormalZReconstruction](https://user-images.githubusercontent.com/27753696/182770518-88ab5134-0005-4b97-b9ee-a45e2ae8e087.gif)

* Deferred Clustered View Space Normal Z Reconstruction Encoding

![DCViewSpaceNormalZReconstruction](https://user-images.githubusercontent.com/27753696/182770536-ef15d474-3611-4f9f-8641-b9eb5b28caf9.gif)

### Normals

* Forward Clustered Reference

![FCViewSpaceNormalZReconstructionNormal](https://user-images.githubusercontent.com/27753696/182770511-1259957f-9194-479d-8b64-869ad339af48.gif)

* Deferred Clustered View Space Normal Z Reconstruction Encoding

![DCViewSpaceNormalZReconstructionNormal](https://user-images.githubusercontent.com/27753696/182770526-eabcff9f-c5db-4341-8e5e-e9c17b44e07e.gif)

## Spherical Coordinates

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Encoded Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Encoded Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 n)
{
    return half4((half2(atan2(n.y, n.x) / PI_F, n.z) + 1.0) * 0.5, 0.0, 0.0);
}
```

```c
half3 BaseDecode(half2 enc)
{
    half2 ang = enc * 2.0 - 1.0;
    half2 scth;
    sincos(ang.x * PI_F, scth.x, scth.y);
    half2 scphi = half2(sqrt(1.0 - ang.y * ang.y), ang.y);
    return half3(scth.y * scphi.x, scth.x * scphi.x, scphi.y);
}
```

### Result

* Forward Clustered Reference

![FCSphericalCoordinates](https://user-images.githubusercontent.com/27753696/182747941-4c284fc2-c026-4736-8788-7268c324abd2.gif)

* Deferred Clustered Spherical Coordinates Normal Encoding

![DCSphericalCoordinates](https://user-images.githubusercontent.com/27753696/182747922-a7f7b27a-b1d3-4dbf-928a-5b146e8f7047.gif)

### Normals

* Forward Clustered Reference

![FCSphericalCoordinatesNormal](https://user-images.githubusercontent.com/27753696/182747947-b7e719a4-2463-44fd-beef-c5ba8a6da2f7.gif)

* Deferred Clustered Spherical Coordinates Normal Encoding

![DCSphericalCoordinatesNormal](https://user-images.githubusercontent.com/27753696/182747949-fd67eaa5-b66e-4620-9847-6105cf951f26.gif)


## Spheremap Transform

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Encoded Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Encoded Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

### Cry Engine 3

Encoding:

```c
half2 BaseEncode(half3 n)
{
    half2 enc = normalize(n.xy) * (sqrt(-n.z * 0.5 + 0.5));
    enc = enc * 0.5 + 0.5;
    return enc;
}
```

```c
half3 BaseDecode(half2 enc, float4x4 invViewMatrix)
{
    half4 nn = half4(enc, 0.0, 0.0) * half4(2.0, 2.0, 0.0, 0.0) + half4(-1.0, -1.0, 1.0, -1.0);
    half l = dot(nn.xyz, -nn.xyw);
    l = l < 0.0f ? FLT_MIN : l;
    nn.z = l;
    nn.xy *= sqrt(l);
    half3 n = nn.xyz * 2.0 + half3(0.0, 0.0, -1.0);
    n = normalize(mul(invViewMatrix, float4(n, 0.0))).xyz;
    return n;
}
```

#### Result

* Forward Clustered Reference

![FCSpheremapTransformCrysis](https://user-images.githubusercontent.com/27753696/182777709-3d33ea6d-913f-4420-bcd1-9a37a4387590.gif)

* Deferred Clustered Spheremap Transform Normal Encoding

![DCSpheremapTransformCrysis](https://user-images.githubusercontent.com/27753696/182777680-f58aa708-aac1-4c77-b27f-e20f48cfa0a5.gif)

#### Normals

* Forward Clustered Reference

![FCSpheremapTransformCrysisNormal](https://user-images.githubusercontent.com/27753696/182777702-50ffb94e-239e-4470-9e33-9083756f721a.gif)

* Deferred Clustered Spheremap Transform Normal Encoding

![DCSpheremapTransformCrysisNormal](https://user-images.githubusercontent.com/27753696/182777693-27210fb0-a0cc-489c-bd85-8658c933e294.gif)

### Lambert Azimuthal Equal-Area Projection

Encoding:

```c
half2 BaseEncode(half3 n)
{
    half f = sqrt(8.0 * n.z + 8.0);
    return n.xy / f + 0.5;
}
```

```c
half3 BaseDecode(half2 enc, float4x4 invViewMatrix)
{
    half2 fenc = enc * 4.0 - 2.0;
    half f = dot(fenc, fenc);
    half g = sqrt(1.0 - f / 4.0);
    half3 n;
    n.xy = fenc * g;
    n.z = 1.0 - f / 2.0;
    n = normalize(mul(invViewMatrix, float4(n, 0.0))).xyz;
    return n;
}
```

#### Result

* Forward Clustered Reference

![FCSpheremapTransformLambert](https://user-images.githubusercontent.com/27753696/182779621-af34e156-a936-4cf6-b0f1-c7cf70dcfc69.gif)

* Deferred Clustered Spheremap Transform Normal Encoding

![DCSpheremapTransformLambert](https://user-images.githubusercontent.com/27753696/182779607-058a4521-e613-43ba-8468-c83782a67e3f.gif)

#### Normals

* Forward Clustered Reference

![FCSpheremapTransformLambertNormal](https://user-images.githubusercontent.com/27753696/182779629-a09d76c3-77d4-489e-8a5b-56083871391c.gif)

* Deferred Clustered Spheremap Transform Normal Encoding

![DCSpheremapTransformLambertNormal](https://user-images.githubusercontent.com/27753696/182779596-b98e995b-54ae-48e9-b895-24d23b2720c4.gif)

## Flickering Issue

In deferred pipeline's lighting phase, the pixel shader retrives the depth value from the depth buffer, and reconstruct the world position from clip-space coordinates.

```c
cbuffer ConstantBuffer : register(b??)
{
    float4x4 InvViewProj
    uint2 ViewportSize;
};

Texture2D<float> texDepth : register(t??);

struct VSOutput
{
    sample float4 projPos : SV_Position;
    sample float3 worldPos : WorldPos;
    sample float2 uv : TexCoord0;
};

[RootSignature(Renderer_RootSig)]
float3 main(VSOutput vsOutput) : SV_Target
{
    ...
    uint2 pixelPos = uint2(vsOutput.projPos.xy);
    ...
    float depth = texDepth[pixelPos];
    float4 clipSpacePosition = float4((vsOutput.projPos.x / ViewportSize.x) * 2.0 - 1.0, (vsOutput.projPos.y / ViewportSize.y) * 2.0 - 1.0, depth, 1.0);
    clipSpacePosition.y *= -1.0;
    float4 worldPos = mul(InvViewProj, clipSpacePosition);
    worldPos /= worldPos.w;
    ...
}
```

# 08.05

## Performance Comparison (Killzone-based GBuffer vs Thin GBuffer)

GBuffer Layout:

* Killzone-based GBuffer:

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.G G11F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.B B10F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Normal.X R16F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Normal.Y G16F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Normal.Z B16F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">A16F</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">World Pos.X or Specular Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">World Pos.Y or Specular Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">World Pos.Z or Specular Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Specular Mask A8U</td>
</tr>
<tr>
<td>RT 3</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8U</td>
</tr>
</tbody>
</table>

Total **160 bits**, 20 bytes. 41,472,000 bytes(41.472 MB) needed per back buffer in swap chain for a single FHD resolution(1920 &times; 1080) buffer.

* Thin GBuffer:

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.G G11F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.B B10F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Octahedral Encoded Normal.X R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Octahedral Encoded Normal.Y G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Octahedral Encoded Normal.Z B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8U</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Specular Mask A8U</td>
</tr>
</tbody>
</table>

Total **96 bits**, 12 bytes. 24,883,200 bytes(24.8832 MB) needed per back buffer in swap chain for a single FHD resolution(1920 &times; 1080) buffer.

### Frame Duration

* All Pipelines

![ThinGBufferFrameDurationAll](https://user-images.githubusercontent.com/27753696/183037699-ea824116-7084-4fa7-9a16-900f96dc11bc.png)

* Tiled Pipelines

![ThinGBufferFrameDurationTiled](https://user-images.githubusercontent.com/27753696/183037704-99a7615b-abf0-40a4-8fa6-aa14ce71f8cd.png)

* Clustered vs Tiled Pipelines

![ThinGBufferFrameDurationClustered](https://user-images.githubusercontent.com/27753696/183037701-98569465-0760-4fee-b39d-08ad89ab0332.png)

### Render Color Duration

* All Pipelines

![ThinGBufferRenderColorDurationAll](https://user-images.githubusercontent.com/27753696/183037897-039d0dcb-6126-4352-b410-8455930c57a6.png)

* Tiled Pipelines

![ThinGBufferRenderColorDurationTiled](https://user-images.githubusercontent.com/27753696/183037901-d808ec5c-6cf4-4045-8ef0-24a380f73401.png)

* Clustered vs Tiled Pipelines

![ThinGBufferRenderColorDurationClustered](https://user-images.githubusercontent.com/27753696/183037898-7e930091-47b4-4eac-a72c-7e873efa4fc5.png)

### Geometry Phase Duration

![ThinGBufferGeometryPhaseDurationAll](https://user-images.githubusercontent.com/27753696/183037981-6161b0fb-ab00-4c04-9733-de868c42c60d.png)

### Lighting Phase Duration

* All Pipelines

![ThinGBufferLightPhaseDurationAll](https://user-images.githubusercontent.com/27753696/183037875-75e934f9-9a2c-4748-9170-7676d479360b.png)

* Tiled Pipelines

![ThinGBufferLightPhaseDurationTiled](https://user-images.githubusercontent.com/27753696/183037888-b58191f0-8338-4be1-929b-20507aa9c709.png)

* Clustered vs Tiled Pipelines

![ThinGBufferLightPhaseDurationClustered](https://user-images.githubusercontent.com/27753696/183037885-573ce07a-ead2-45de-940b-1733ba9007aa.png)

## Normal Compression Performance Comparison

### Frame Duration

![NormalCompressionFrameDurationNoDefault](https://user-images.githubusercontent.com/27753696/183320097-9e375242-13c9-471e-8101-f25ff7eb10f9.png)

### Render Color Duration

![NormalCompressionRenderColorDurationNoDefault](https://user-images.githubusercontent.com/27753696/183320116-49279c92-7a36-400b-81fc-bd9f27950363.png)

### Geometry Phase Duration

![NormalCompressionGeometryPhaseDurationNoDefault](https://user-images.githubusercontent.com/27753696/183320100-8e1c6a60-d4cd-4744-a07c-479a24f74943.png)

### Lighting Phase Duration

![NormalCompressionLightingPhaseDurationNoDefault](https://user-images.githubusercontent.com/27753696/183320110-e19e220b-620d-49d7-809a-623f31474a91.png)

# 08.08

* Fixed normal encoding / decoding resulting in nan normals
* Fixing:
    * Wrong timestamp query when recording geometry pass
    * Parallel reduction for Z bounds detection
* Implementing:
    * Conservative Rasterization based Clustered Shading