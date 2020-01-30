Here is a list of projects currently available in the lab, usually for Masters students at UCL. Note that the lab works on protein bioinformatics and so we are unable to supervise projects on DNA/genomics/genetics problems. If you are interested in the following project ideas, or something similar, then feel free to contact Prof. David Jones by e-mail at d.t.jones [at] ucl.ac.uk. You might get more ideas by looking at our [lab web page](http://bioinf.cs.ucl.ac.uk/introduction/) as well.

## Developing an open source implementation of AlphaFold
AlphaFold was a project we collaborated on with DeepMind to advance the state-of-the-art in protein structure prediction using deep learning methods. It was highly successful and was the overall winner of the 13th CASP experiment, held in 2018, and was headline news. The project here would entail building a free open source re-implementation of the AlphaFold protein structure prediction method. A full description of the method, plus some exemplar code (see [Github link](https://github.com/deepmind/deepmind-research/tree/master/alphafold_casp13)) can be found in the Nature paper [here](https://t.co/L2WMsr0QXQ?amp=1).

Having an open-source implementation of the method would open up the methods to the wider research community and allow further development of the method by researchers. As a subset of the overall project, one key missing component in the currently released code would be the algorithm for folding proteins using gradient descent. So, as a minimum coding an efficient implementation of that part of the method and perhaps improving it, would also be an interesting and worthwhile project.

## Developing More Efficient Amino Acid Covariation Algorithms
The project entails developing a new algorithm for covariation-based protein contact prediction, based on our existing PSICOV method. PSICOV is described in [this paper](https://academic.oup.com/bioinformatics/article/28/2/184/198108).

Although this method is highly successful, it is slow and has become a bottleneck in developing methods which can handle larger proteins. We are looking to develop a more efficient algorithm which produces very similar results, but which does not rely on the slow iterative Graphical Lasso algorithm. One possibility would be to use quadratic approximations of Sparse Inverse Covariation Estimation methods, and so one useful direction the project would take would be to develop a new open source C implementation of PSICOV implemented with just such an approach. It would be essential for the new algorithm to closely mimic the results of the existing methods, and so accurate benchmarking of the developed algorithm would be needed. A further possible way to accelerate the method would be to look at parallelisation of the algorithm e.g. using CUDA. Programming requirements would be C or possibly Python/Numpy with C extensions.

## End-to-end Deep Learning-based Protein Folding
The project entails extending our existing work on using deep learning for protein tertiary structure prediction to make the whole procedure a differentiable end-to-end process. Our current method is described in [this paper](https://www.nature.com/articles/s41467-019-11994-0) and the code is available [here.](https://github.com/psipred/DMPfold)

Although this method is highly successful, we are keen to continue improving it, and one exciting possibility is to build a neural network architecture that can directly output protein structures, rather than relying on other pieces of software to generate structures from the predicted distance distributions.

The first example of an end-to-end differentiable protein folding model is described in [this paper.](https://www.biorxiv.org/content/biorxiv/early/2018/08/29/265231.full-text.pdf)

The basic idea would therefore be to combine these two approaches into a new folding method that could perhaps push the state-of-the-art of de novo protein structure prediction.

Our current DMPfold system is implemented in PyTorch, and so the project would need you to work in that framework (and in Python). If you already are familiar with PyTorch then that would be an advantage, but it's fairly easy to learn PyTorch if you are already comfortable in something like Tensorflow for example - and indeed you'll quickly find that PyTorch is much nicer to use than Tensorflow! The project does require a reasonable level of programming ability and knowledge of deep learning techniques, especially recurrent nets.

A possibly good starting point for the project might be this (unofficial and untested) PyTorch implementation of the RGN method that someone has made available [at this link.](https://github.com/conradry/pytorch-rgn)

## End-to-end Deep Learning-based RNA Folding
Similar to the work on end-to-end differentiable folding of proteins, a further interesting application would be to look at RNA folding using similar approaches.
The first example of an end-to-end differentiable protein folding model is described in [this paper.](https://www.biorxiv.org/content/biorxiv/early/2018/08/29/265231.full-text.pdf)

Current approaches to RNA folding are probably best illustrated by the following paper: [link](https://www.biorxiv.org/content/biorxiv/early/2018/08/29/265231.full-text.pdf)


Also, of relevance to the project, deep neural networks have already been used to identify contacts between RNA bases: [link](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-019-3099-4)

The basic idea would therefore be to design a coarse-grained model of RNA folding using Recurrent Neural Nets, and then attempt to train such a network to fold RNA structures rather than proteins. Requirements for this project would include a high level of competence in Python programming, some machine learning / neural network knowledge, plus some basic bioinformatics knowledge.

A possibly good starting point for the project might be this (unofficial and untested) PyTorch implementation of the RGN method for protein folding that someone has made available [at this link.](https://github.com/conradry/pytorch-rgn)