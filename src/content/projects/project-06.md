---
title: 'Reverse Image Search Engine'
description: "Internship project at Pacific Northwest National Laboratory"
image:
    url: '/suli/vector_search.png'
    alt: 'icon'
video: ''
worksImage1:
    url: '/suli/slides.png'
    alt: 'slide'
worksImage2:
    url: '/suli/cert.png'
    alt: 'certificate of completion'
platform: Docker, AWS S3, AWS Lambda
stack: Python, OpenSearch/ElasticSearch, Pytorch
website: https://www.pnnl.gov/suli-internships
github: ""
date: August - December 2022
---

During my internship at Pacific Northwest National Labs, I conducted exploratory research to make a reverse image search engine.

The idea was to use a [pre-trained classification model ](https://docs.pytorch.org/vision/stable/models/resnet.html) to create [embeddings](https://www.elastic.co/what-is/vector-embedding) of images. This would be cheap to implement because it would require no additional training of the model. Images could then be searched by [vector similarity](https://www.geeksforgeeks.org/nlp/what-is-vector-search/) in a [database ](https://opensearch.org/)

My work tested how effective using a [centroid](https://en.wikipedia.org/wiki/Centroid) of multiple embeddings would be at finding images. 

I implemented it using vector databases on local Docker and [AWS](https://aws.amazon.com/) OpenSearch instances. Through this I developed a familiarity with Docker, AWS, [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux), and Visual Studio Code.

I created python code to observe the properties of the embeddings of different kinds of images. I visualized embeddings using dimensionality reduction techniques like [TSNE](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding) and [PCA](https://en.wikipedia.org/wiki/Principal_component_analysis). The effectiveness of the image search was evaluated using the [Recall metric](https://en.wikipedia.org/wiki/Precision_and_recall).

I learned to become a better researcher from this experience and I had a fun time.


Links:
- [Presentation Slides](/suli/PNNL%20F2022%20Slides%20Final%20Draft.pdf)
- [Paper](/suli/PNNL%20F2022%20Paper%20Final%20Draft.pdf)
- [Certificate of Completion](/suli/Certificate.pdf)

Acknowledgements:
- Derek Tropf - Mentor
- Melissa Swift -  Co-Mentor

