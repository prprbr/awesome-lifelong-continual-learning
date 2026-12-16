# awesome-continual-learning / awesome-lifelong-learning
The objective of continual learning is to have machines replicate human-like learning of being able to sequentially learn new tasks and observations while still being able to retain the knowledge obtained from past experiences.

The following is a list of papers, blogs, datasets and software in the field of lifelong / continual / sequential / incremental machine learning. 

## Contents
- [Papers](#papers)
- [Datasets](#dataset)
- [Startups](#startups)
- [Blogs](#blogs)
- [Workshops](#workshops)

 
  
# Papers
## Theory & Surveys

- An empirical investigation of catastrophic forgetting in gradient-based neural networks. (2013) [[paper]](https://arxiv.org/abs/1312.6211)
> *Talks about the problem of forgetting in neural nets and advantage of using dropout*
- Catastrophic interference in connectionist networks: The sequential learning problem. (1989) [[paper]](https://www.sciencedirect.com/science/article/pii/S0079742108605368)
> *One of the earliest papers introducing the concept of forgetting in learning modules*
- Continual Lifelong Learning with Neural Networks: A Review (2018) [[paper]](https://arxiv.org/abs/1802.07569)
> *An exhaustive survey paper on different approaches for continual or lifelong learning*
- Making memories last: the synaptic tagging and capture hypothesis. (2011) [[paper]](https://www.ncbi.nlm.nih.gov/pubmed/21170072)
> *A neuroscientific perspective on synaptic learning*
- A massively parallel architecture for a self-organizing neural pattern recognition machine (1989) [[paper]](http://sites.bu.edu/steveg/files/2016/06/CarGro1987CVGIP.pdf)
> *Talks about the tradeoff between stability (ability to preserve past knowledge) and plasticity (ability to rapidly learn new stuffs)*
- Lifelong Machine Learning (2016)
> *A book on this topic [[draft]](https://www.cs.uic.edu/~liub/lifelong-machine-learning-draft.pdf)*

## Approaches
-  Overcoming catastrophic forgetting in neural networks. (2016) [[paper]](https://arxiv.org/abs/1612.00796) [[Blog]](https://deepmind.com/blog/enabling-continual-learning-in-neural-networks/) [[Unofficial Implementation]](https://github.com/ariseff/overcoming-catastrophic)
> *Penalty applied in the learning process to restrict or consolidate those weights (EWC) that were important (by Fisher information matrix) for the older tasks to change*  
- Less-forgetting learning in deep neural networks (2016) [[paper]](https://arxiv.org/abs/1607.00122)
> *Regularization based technique by discouraging the final hidden layer's neural representation to change much* 
- Learning without forgetting (2016) [[paper]](https://arxiv.org/pdf/1606.09282) [[Code]](https://github.com/lizhitwo/LearningWithoutForgetting)
> *Uses knowledge distillation based regularization by trying to enforce that the predictions of the new data using the old task's neural parameters do not change much while sequentially learning from the new data only* 
- Gradient Episodic Memory for continual learning (2017) [[paper]](https://arxiv.org/abs/1706.08840) [[Code]](https://github.com/facebookresearch/GradientEpisodicMemory)
> *explain.  An efficient version has been recently proposed in this 2019 [[paper]](https://openreview.net/forum?id=Hkf2_sC5FX)*
- iCaRL: Incremental Classifier and Representation Learning (2017) [[paper]](https://arxiv.org/abs/1611.07725) [[Code]](https://github.com/srebuffi/iCaRL)
> *Uses herding to select a representative exemplar subset in the process of sequentially learning new classes of data*
- Subset Replay based Continual Learning for Scalable Improvement of Autonomous Systems (2018) [[paper]](http://openaccess.thecvf.com/content_cvpr_2018_workshops/papers/w14/Brahma_Subset_Replay_Based_CVPR_2018_paper.pdf)
> *Uses neural net's features to do a near online submodular subset selection of the previous examples and replays it during the newer learning sessions*
- Continual learning with deep generative replay (2017) [[paper]](https://arxiv.org/abs/1705.08690)
> *Without storing the whole or any of the previous training examples, it trains task specific GANs to generate and replay these older examples during the process of learning new tasks*
- Encoder based lifelong learning  (2017) [[paper]](https://arxiv.org/abs/1704.01920)  [[Code]](https://github.com/rahafaljundi/Encoder-Based-Lifelong-learning)
> *Similar to generative replay but it uses an autoencoder instead of a GAN to replay the previously learned data*
- Continual Learning Through Synaptic Intelligence (2017) [[paper]](https://arxiv.org/abs/1703.04200)  [[Code]](https://github.com/ganguli-lab/pathint)
> *Similar to EWC but instead of Fisher information, the importance scores of each weight is computer online along the learning trajectory*
- Memory Efficient Experience Replay for Streaming Learning (2018) [[paper]](https://arxiv.org/pdf/1809.05922.pdf)
> *Explores stream clustering approaches to store subsets to be rehearsed later while learning new data or tasks*
- Measuring Catastrophic Forgetting in Neural Networks (2017) [[paper]](https://arxiv.org/pdf/1708.02072.pdf)
> *New metrics proposed to measure a model's ability to retain past knowledge and acquiring new knowledge*
- Memory Replay GANs: learning to generate images from new categories without forgetting (2018) [[paper]](https://arxiv.org/pdf/1809.02058.pdf) [[code]](https://github.com/WuChenshen/MeRGAN)
> *Another GAN based method to conditionally generate and replay previously learnt data in future learning sessions*
- Learning to Learn without Forgetting by Maximizing Transfer and Minimizing Interference. (2019) [[paper]](https://openreview.net/pdf?id=B1gTShAct7)  [[code]](https://github.com/mattriemer/MER) 
> *Tries to combine reservoir sampling based experience replay with optimization based metalearning*
- Overcoming Catastrophic Forgetting for Continual Learning via Model Adaptation (2019) [[paper]](https://openreview.net/pdf?id=ryGvcoA5YX)
> *In addition to a previous data generator, this paper also has a dynamic weights or parameter generator.*
- Progressive Neural Networks (2016) [[paper]](https://arxiv.org/pdf/1606.04671.pdf)
> *multi-column approach where a new column is added with the advent of a new task and each layer takes input from the previous layer of itself as well as previous column*
- Progress & Compress A scalable continual learning approach (2018) [[paper]](https://arxiv.org/pdf/1606.04671.pdf)
> *Two phases work in alternation. Progress phase is similar as above but Compress phase distills the knowledge into a knowledge base using EWC*
- Reinforced Continual learning [[paper]](https://papers.nips.cc/paper/7369-reinforced-continual-learning.pdf)
> *uses RL to adptively expands the neural network when a new task arrives*
- Do not Forget to Attend to Uncertainty while Mitigating Catastrophic Forgetting [[paper]](https://openaccess.thecvf.com/content/WACV2021/papers/Kurmi_Do_Not_Forget_to_Attend_to_Uncertainty_While_Mitigating_Catastrophic_WACV_2021_paper.pdf) [[code]](https://github.com/DelTA-Lab-IITK/Incremental-learning-AU)
> *uses prediction uncertainty information and attention to improve continual learning*
- Survival is the Only Reward: Sustainable Self-Training Through Environment-Mediated Selection (2026) [[paper]](https://arxiv.org/abs/2601.12310) [[code]](https://github.com/EigenformAI/nsl-workbench)
> *A pre-trained language model is fine-tuned over successive generations only on its own behaviours whose effects persisted in a live environment, with no reward model, human labels or LLM judge*



# Datasets
- Core50
- Incremental CIFAR
- Permutated MNIST


# Industry/Startups
- Neurala [[Link]](https://www.neurala.com/tech)
- Cogitai [[Link]](https://www.cogitai.com/)
- Deepmind [[Link]](https://deepmind.com/blog/enabling-continual-learning-in-neural-networks/)

# Blogs
- Why Continual Learning is the key towards Machine Intelligence [[Medium]](https://medium.com/continual-ai/why-continuous-learning-is-the-key-towards-machine-intelligence-1851cb57c308)
- Enabling Continual Learning in Neural Networks, [[Deepmind blog]](https://deepmind.com/blog/enabling-continual-learning-in-neural-networks/)
- IBM’s Quest to Solve the Continual Learning Problem and Build Neural Networks Without Amnesia [[link]](https://towardsdatascience.com/ibms-quest-to-solve-the-continual-learning-problem-and-build-neural-networks-without-amnesia-7ca70a41d07f)
- Continual AI website[[link]](https://www.continualai.org/home/)

# Workshops
- [[NIPS 2016 Workshop]](https://sites.google.com/site/cldlnips2016/)
- [[NIPS 2018 Workshop]](https://sites.google.com/view/continual2018)
- [[CVPR 2017 Workshop]](https://erodner.github.io/continuouslearningcvpr2017/)
- [[ICML 2017 Workshop]](http://rlabstraction2016.wixsite.com/icml-2017)
- [[IJCAI 2018 workshop]](https://sites.google.com/view/llarla2018/home)
- [[COSYNE 2019]](http://www.cosyne.org/c/index.php?title=Workshops2019_learning)
