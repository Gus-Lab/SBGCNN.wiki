# MM POST PREPROC

[toc]

---

## Functional Connectivity and Time Series

Extract time series and correlation matrix based on AAL and Lausanne Atlas, save the results as JSON file. Create a connection measure where $conn = \sqrt{(1-corr)/2}$.

```python
# coding: utf-8

# In[1]:


from nilearn import datasets
from os import listdir
from os.path import isfile, isdir, join, basename

# dataset = datasets.fetch_atlas_harvard_oxford('cort-maxprob-thr25-2mm')
# dataset = datasets.fetch_atlas_surf_destrieux()
# dataset = datasets.fetch_atlas_aal()
# atlas_filename = dataset.maps
# labels = dataset.labels

atlas_list = [f for f in listdir('/home/huze/Atlases') if f.endswith('.nii.gz')]
for atlas_filename in atlas_list:
    atlas_name = atlas_filename.strip('.MNI152.nii.gz')
    atlas_file_path = join('/home/huze/Atlases', atlas_filename)
    from nilearn.input_data import NiftiLabelsMasker
    masker = NiftiLabelsMasker(labels_img=atlas_file_path, standardize=True,
                            memory='nilearn_cache', verbose=5)

    from nilearn.connectome import ConnectivityMeasure
    correlation_measure = ConnectivityMeasure(kind='correlation')


    # In[3]:


    working_dir = '/data/huze/MRS/FEAT.linear'

    feat_list = [f for f in listdir(working_dir) if f.endswith('.feat')]
    correlation_dict = dict()
    time_series_dict = dict()


    # In[24]:


    for feat in feat_list:
        subj_name = feat.strip('.feat')
        fmri_filenames = join(working_dir, feat, 'filtered_func_data.nii.gz')
        time_series = masker.fit_transform(fmri_filenames)
        correlation_matrix = correlation_measure.fit_transform([time_series])[0]
        correlation_dict.update({subj_name: correlation_matrix})
        time_series_dict.update({subj_name: time_series})


    # In[25]:


    import codecs, json
    import numpy as np

    class NumpyEncoder(json.JSONEncoder):
        def default(self, obj):
            if isinstance(obj, np.ndarray):
                return obj.tolist()
            return json.JSONEncoder.default(self, obj)

    json.dump(correlation_dict, codecs.open('/data/huze/MRS/correlation_matrix_{}.json'.format(atlas_name),
                                            'w', encoding='utf-8'), separators=(',', ':'),
                                            sort_keys=True, indent=4, cls=NumpyEncoder)
    json.dump(time_series_dict, codecs.open('/data/huze/MRS/time_series_{}.json'.format(atlas_name),
                                            'w', encoding='utf-8'), separators=(',', ':'),
                                            sort_keys=True, indent=4, cls=NumpyEncoder)

    # In[27]:


    connection_dict = dict()
    for subj, corr in correlation_dict.items():
        conn = np.sqrt((1-corr)/2)
        connection_dict.update({subj: conn})


    # In[28]:


    json.dump(connection_dict, codecs.open('/data/huze/MRS/connection_matrix_{}.json'.format(atlas_name),
                                        'w', encoding='utf-8'), separators=(',', ':'), 
                                            sort_keys=True, indent=4, cls=NumpyEncoder)
```

Plotting the results at Lausanne scale 250
Code for plotting temporarily available at http://121.48.165.31:8888/notebooks/Untitled13.ipynb?kernel_name=python3#

- correlation matrix
![](https://i.imgur.com/nDaf2ZS.png)

- connection measure ($conn = \sqrt{(1-corr)/2}$)
![](https://i.imgur.com/NkvRoOl.png)

:::success
Time series and correlation matrix saved at `/data/huze/MRS/TSCM`
:::

---

## Anatomical Properties

Compute anatomical statistics from FreeSurfer software on custom atlas (Lausanne). 

:::info
**Note**: The `.gcs` atlas file required by FreeSurfer can be downloaded at https://github.com/mattcieslak/easy_lausanne/tree/master/data/colortable_and_gcs/my_atlas_gcs , or created by [mris_ca_train](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation)
:::

Run `mris_ca_label` and `mris_anatomical_stats` to compute FreeSurfer cortical parcellation anatomical statistics, parallelize the whole work in bash script `run_myaparc.sh`
```shell
myaparc() {
        myaparc_dir=/home/huze/easy_lausanne/data/colortable_and_gcs/my_atlas_gcs/
        sbj=$1
        for scale in 36 60 125 250; do
                mris_ca_label -l $sbj/label/lh.cortex.label -aseg $sbj/mri/aseg.presurf.mgz -seed 1234 $sbj lh $sbj/surf/lh.sphere.reg $myaparc_dir/myatlas_${scale}_lh.gcs $sbj/label/lh.aparc.myatlas_${scale}.annot
                mris_anatomical_stats -th3 -mgz -cortex $sbj/label/lh.cortex.label -f $sbj/stats/lh.aparc.myatlas_${scale}.stats -b -a $sbj/label/lh.aparc.myatlas_${scale}.annot -c $sbj/label/aparc.annot.myatlas_${scale}.ctab $sbj lh white
                mris_ca_label -l $sbj/label/rh.cortex.label -aseg $sbj/mri/aseg.presurf.mgz -seed 1234 $sbj rh $sbj/surf/rh.sphere.reg $myaparc_dir/myatlas_${scale}_rh.gcs $sbj/label/rh.aparc.myatlas_${scale}.annot
                mris_anatomical_stats -th3 -mgz -cortex $sbj/label/rh.cortex.label -f $sbj/stats/rh.aparc.myatlas_${scale}.stats -b -a $sbj/label/rh.aparc.myatlas_${scale}.annot -c $sbj/label/aparc.annot.myatlas_${scale}.ctab $sbj rh white
        done
}
export -f myaparc
cat subject_list | parallel myaparc
```

Example output at Lausanne scale 36 `/data/huze/Fs.subjects/3044_1/stats/lh.aparc.myatlas_36.stats`
```
# Table of FreeSurfer cortical parcellation anatomical statistics
#
# CreationTime 2019/02/14-07:07:07-GMT
# generating_program mris_anatomical_stats
# cvs_version $Id: mris_anatomical_stats.c,v 1.79 2016/03/14 15:15:34 greve Exp $
# mrisurf.c-cvs_version $Id: mrisurf.c,v 1.781.2.6 2016/12/27 16:47:14 zkaufman Exp $
# cmdline mris_anatomical_stats -th3 -mgz -cortex 3044_1/label/lh.cortex.label -f 3044_1/stats/lh.aparc.myatlas_36.stats -b -a 3044_1/label/lh.aparc.myatlas_36.annot -c 3044_1/label/aparc.annot.myatlas_36.ctab 3044_1 lh white
# sysname  Linux
# hostname amax-59
# machine  x86_64
# user     huze
#
# SUBJECTS_DIR /data/huze/Fs.subjects
# anatomy_type surface
# subjectname 3044_1
# hemi lh
# AnnotationFile 3044_1/label/lh.aparc.myatlas_36.annot
# AnnotationFileTimeStamp (null)
# Measure Cortex, NumVert, Number of Vertices, 27540, unitless
# Measure Cortex, WhiteSurfArea, White Surface Total Area, 19369.5, mm^2
# Measure Cortex, MeanThickness, Mean Thickness, 2.62916, mm
# Measure BrainSeg, BrainSegVol, Brain Segmentation Volume, 394414.000000, mm^3
# Measure BrainSegNotVent, BrainSegVolNotVent, Brain Segmentation Volume Without Ventricles, 384309.000000, mm^3
# Measure BrainSegNotVentSurf, BrainSegVolNotVentSurf, Brain Segmentation Volume Without Ventricles from Surf, 382470.098438, mm^3
# Measure Cortex, CortexVol Total cortical gray matter volume, 141547.903830, mm^3
# Measure SupraTentorial, SupraTentorialVol, Supratentorial volume, 285437.098438, mm^3
# Measure SupraTentorialNotVent, SupraTentorialVolNotVent, Supratentorial volume, 278947.098438, mm^3
# Measure EstimatedTotalIntraCranialVol, eTIV, Estimated Total Intracranial Volume, 1139295.430837, mm^3
# NTableCols 10
# TableCol  1 ColHeader StructName
# TableCol  1 FieldName Structure Name
# TableCol  1 Units     NA
# TableCol  2 ColHeader NumVert
# TableCol  2 FieldName Number of Vertices
# TableCol  2 Units     unitless
# TableCol  3 ColHeader SurfArea
# TableCol  3 FieldName Surface Area
# TableCol  3 Units     mm^2
# TableCol  4 ColHeader GrayVol
# TableCol  4 FieldName Gray Matter Volume
# TableCol  4 Units     mm^3
# TableCol  5 ColHeader ThickAvg
# TableCol  5 FieldName Average Thickness
# TableCol  5 Units     mm
# TableCol  6 ColHeader ThickStd
# TableCol  6 FieldName Thickness StdDev
# TableCol  6 Units     mm
# TableCol  7 ColHeader MeanCurv
# TableCol  7 FieldName Integrated Rectified Mean Curvature
# TableCol  7 Units     mm^-1
# TableCol  8 ColHeader GausCurv
# TableCol  8 FieldName Integrated Rectified Gaussian Curvature
# TableCol  8 Units     mm^-2
# TableCol  9 ColHeader  FoldInd
# TableCol  9 FieldName  Folding Index
# TableCol  9 Units      unitless
# TableCol 10 ColHeader CurvInd
# TableCol 10 FieldName Intrinsic Curvature Index
# TableCol 10 Units     unitless
# ColHeaders StructName NumVert SurfArea GrayVol ThickAvg ThickStd MeanCurv GausCurv FoldInd CurvInd
bankssts                                  461    296   1549  3.007 1.075     0.165     0.080       11     1.2
caudalanteriorcingulate                   280    222    553  2.820 0.504     0.155     0.070        3     0.7
caudalmiddlefrontal                       634    452   1299  2.786 0.878     0.163     0.075       13     2.2
cuneus                                    194    127    404  2.589 0.595     0.108     0.043        2     0.3
fusiform                                  103     78    226  2.586 0.842     0.249     0.125        3     0.7
inferiorparietal                         2137   1671   4659  2.189 0.741     0.175     0.072       44     7.1
inferiortemporal                          159    108    260  1.811 0.752     0.201     0.095        4     0.7
isthmuscingulate                          235    151    416  2.718 0.984     0.127     0.032        4     0.3
lateraloccipital                          958    724   1798  2.611 0.875     0.183     0.070       16     3.1
lateralorbitofrontal                      816    585   2002  3.181 1.281     0.138     0.068       13     2.4
lingual                                   107     54    154  3.222 0.713     0.189     0.078        4     0.3
medialorbitofrontal                       597    406   1069  2.193 0.706     0.156     0.087       13     1.7
middletemporal                            842    624   2055  2.582 0.828     0.205     0.101       24     4.1
paracentral                               593    390    983  2.365 0.692     0.092     0.027        4     0.4
parsopercularis                           745    498   2578  3.317 0.970     0.144     0.059       14     1.5
parsorbitalis                             192    106    427  3.089 0.890     0.133     0.057        3     0.4
parstriangularis                          989   1072   3581  2.656 0.871     0.201     0.076       26     3.3
pericalcarine                             114     70    248  2.783 0.801     0.092     0.036        1     0.1
postcentral                              1801   1163   3449  2.580 0.830     0.159     0.089       47     7.1
posteriorcingulate                        760    503   1479  2.742 0.805     0.127     0.074       21     3.1
precentral                               1685   1112   3057  2.574 0.855     0.150     0.061       26     4.2
precuneus                                1081    753   2396  2.896 0.894     0.127     0.050       11     2.2
rostralanteriorcingulate                  249    170    368  2.147 0.523     0.149     0.027        4     0.3
rostralmiddlefrontal                     1784   1146   4053  2.726 0.902     0.151     0.077       42     5.4
superiorfrontal                          3437   2290   8893  2.795 0.890     0.141     0.061       52     8.4
superiorparietal                         2077   1629   5507  2.499 0.860     0.172     0.066       38     5.8
superiortemporal                         1239    842   2544  2.503 0.702     0.140     0.054       20     2.9
supramarginal                            2024   1265   4162  2.559 0.817     0.155     0.077       40     6.4
frontalpole                               191    130    557  2.492 0.832     0.173     0.067        4     0.6
transversetemporal                        189    115    200  2.171 0.605     0.132     0.084        4     0.8
insula                                    867    617   2084  2.536 0.832     0.092     0.035        9     1.4
```

:::success
Stats saved at /data/huze/Fs.subjects/$SUBJECT/stats/?h.aparc.myatlas_?.stats
:::

---

## Mapping Node Features to Node

Since the functional connectivity (the graph) and the anatomical properties (the node features) are in the same atlas, so there is a simple map between node and node features by matching the label name and label ID in that atlas.

:::info
**Note**: the map between label ID and label name for Lausanne can be downloaded at https://github.com/mattcieslak/easy_lausanne/blob/master/data/parcellation/lausanne2008/ParcellationLausanne2008.xls , but the `.xlsx` form in my code is not exactly the same as this `.xlsx` form
:::

Code for features mapping temporarily available at http://121.48.165.31:8888/notebooks/map_node_feature.ipynb#
```python

# coding: utf-8

# In[1]:


import codecs, json
get_ipython().run_line_magic('matplotlib', 'inline')

import matplotlib
import numpy as np
import matplotlib.pyplot as plt
from nilearn import plotting
import openpyxl
import networkx as nx
from os.path import join


# In[19]:


scale_list = ['60', '125', '250']
G_path = '/data/huze/MRS/G'
conn_dir = '/data/huze/MRS'
graph_dir = '/data/huze/G'
atlas_label_sheet = "/home/huze/Lausanne/LABELS.xlsx"
subject_dir = '/data/huze/Fs.subjects'
subject_list = [line.strip() for line in codecs.open('/data/huze/MRS/T1/done_subject', 'r').readlines()]


# In[28]:


def read_node_feature(subj_id=str, scale=str, hemi=str):
    """
    read anotomical properties generate by FreeSurfer to a dict,
    only one hemisphere
    """
    stats_dict = dict()
    stats_dict.update({'hemi': hemi})
    stats_dict.update({'SubCortical': {'NumVert': 0.0,
                                               'SurfArea': 0.0,
                                               'GrayVol': 0.0,
                                               'ThickAvg': 0.0,
                                               'ThickStd': 0.0,
                                               'MeanCurv': 0.0,
                                               'GausCurv': 0.0,
                                               'FoldInd': 0.0,
                                               'CurvInd': 0.0,
                                               'StructName': 'SubCortical'}
                                  })
    
    stats_file = join(subject_dir, subj_id, 'stats/{0}h.aparc.myatlas_{1}.stats'.format(hemi, scale))
    with open(stats_file, 'r') as infile:
        for line in infile.readlines():
            if not line.startswith('#'):
                StructName = line.split()[0]
                NumVert, SurfArea, GrayVol, ThickAvg, ThickStd, MeanCurv, GausCurv, FoldInd, CurvInd = [float(i) for i in line.split()[1:]]
                stats_dict.update({StructName: {'NumVert': NumVert,
                                               'SurfArea': SurfArea,
                                               'GrayVol': GrayVol,
                                               'ThickAvg': ThickAvg,
                                               'ThickStd': ThickStd,
                                               'MeanCurv': MeanCurv,
                                               'GausCurv': GausCurv,
                                               'FoldInd': FoldInd,
                                               'CurvInd': CurvInd,
                                               'StructName': StructName}
                                  })
    return stats_dict


# In[29]:


stats_dict = read_node_feature('3044_1', '60', 'r')


# In[30]:


stats_dict


# In[31]:


def map_node_feature_to_node_id(subj_id=str, sheet_file=str, scale=str, hemi=str):
    """
    map anotomical properties to node id in the network,
    only one hemisphere
    """
    feature_map_dict = dict()
    
    stats_dict = read_node_feature(subj_id, scale, hemi)
    
    sheet_name = hemi.upper() + '_' + scale
    wb = openpyxl.load_workbook(sheet_file, read_only=True)
    
    for row in wb[sheet_name]:
        label_id, label_name = row[0].value, row[1].value
        try:
            feature_map_dict.update({label_id: stats_dict[label_name]})
        except KeyError as e:
            feature_map_dict.update({label_id: stats_dict['SubCortical']})
            # feature_map_dict[label_id]['StructName'] = label_name  #TODO: fix buggy {'StructName': 'amygdala'}
            # print(label_id, label_name)
            # print(feature_map_dict[label_id])
                
    return feature_map_dict


# In[32]:


feature_map_dict = map_node_feature_to_node_id('3044_1', atlas_label_sheet, '60', 'r')


# In[33]:


feature_map_dict


# In[34]:


def _create_graph(subj_id=str, adj=np.array, scale=str):
    """
    create graph for a single subjcet at one scale
    """
    G = nx.from_numpy_matrix(adj)
    
    feature_map_dict = dict()
    feature_map_dict.update(map_node_feature_to_node_id(subj_id, atlas_label_sheet, scale, 'r'))
    feature_map_dict.update(map_node_feature_to_node_id(subj_id, atlas_label_sheet, scale, 'l'))
    
    for node in G.nodes:
        G.nodes[node].update(feature_map_dict[node+1])
    
    return G


# In[35]:


connection_matrix_dict = json.load(codecs.open('/data/huze/MRS/connection_matrix_QSDR.scale60.thick.json',
                                       'r', encoding='utf-8'))
cm = np.asarray(connection_matrix_dict['3044_1'])
G = _create_graph(subj_id='3044_1', adj=cm, scale='60')


# In[36]:


list(G.nodes(data=True))


# In[37]:


def create_graphs(subject_list, scale_list):
    """
    create graphs at different scale on all subjects
    """
    
    for scale in scale_list:
        conn_file = join(conn_dir, 'connection_matrix_QSDR.scale{0}.thick.json'.format(scale))
        conn_dict = json.load(codecs.open(conn_file, encoding='utf-8'))
        
        for subject in subject_list:
            aji = np.asarray(conn_dict[subject])
            G = _create_graph(subj_id=subject, adj=aji, scale=scale)
            
            subject_G_path = join(G_path, 'subj{0}.scale{1}.graphml'.format(subject, scale))
            nx.write_graphml(G, subject_G_path)


# In[38]:


create_graphs(['3044_1'], ['60'])


# In[39]:


G = nx.read_graphml('/data/huze/MRS/G/subj3059_3.scale125.graphml', node_type=int)


# In[40]:


G.nodes


# In[41]:


scale_list


# In[ ]:


create_graphs(subject_list, scale_list)

```

Note:
- The network is saved as a networkx object in `.graphml` format.
- Subcortical regions (with no anatomical properties) are marked as `SubCortical` with node features set to 0, e.g. 
    > (108,
      {'NumVert': '0',
       'SurfArea': '0',
       'GrayVol': '0',
       'ThickAvg': '0',
       'ThickStd': '0',
       'MeanCurv': '0',
       'GausCurv': '0',
       'FoldInd': '0',
       'CurvInd': '0',
       'StructName': 'SubCortical'})
- Node features are not yet normlizedm

:::success
Graphs saved at `/data/huze/MRS/G`
:::