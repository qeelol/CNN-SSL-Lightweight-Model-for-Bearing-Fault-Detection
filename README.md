# Woosong University Advanced Topics in Machine Learning

## Dataset
Case Western Reserve University Bearing Data Center
https://engineering.case.edu/bearingdatacenter

## Abstract
Bearing faults account for approximately 40% to 50% of rotating machinery failures in industrial settings, and thus early detection is critical for predictive maintenance. 
It is difficult to obtain extensive labeled datasets for failure data, making traditional supervised learning approaches undesirable. 
This study presents a lightweight Convolutional Neural Network (CNN) architecture combined with Self-Supervised Learning (SSL) using the Simple Framework for Contrastive Learning of Visual Representations (SimCLR) framework on the Case Western Reserve University (CWRU) bearing fault dataset. 
The proposed approach tackles label efficiency through contrastive pre-training on unlabeled vibration signals then supervised fine-tuning with limited labels. 
We designed eight domain-specific augmentation techniques for vibration signals including time masking, magnitude warping and segment permutation. 
These results suggest that combining lightweight architectures with self-supervised learning for deployable bearing fault detection systems in resource-constrained industrial IoT environments may be feasible.
