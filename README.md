Download Link: https://assignmentchef.com/product/SOLVED-Eece5644-assignment-3

<p>Question 1 (60%)<br/>
In this exercise, you will train many multilayer perceptrons (MLP) to approximate the class<br/>
label posteriors, using maximum likelihood parameter estimation (equivalently, with minimum<br/>
average cross-entropy loss) to train the MLP. Then, you will use the trained models to approximate<br/>
a MAP classification rule in an attempt to achieve minimum probability of error (i.e. to minimize<br/>
expected loss with 0-1 loss assignments to correct-incorrect decisions).<br/>
Data Distribution: For C = 4 classes with uniform priors, specify Gaussian class-conditional<br/>
pdfs for a 3-dimensional real-valued random vector x (pick your own mean vectors and covariance<br/>
matrices for each class). Try to adjust the parameters of the data distribution so that the MAP<br/>
classifier that uses the true data pdf achieves between 10%−20% probability of error.<br/>
MLP Structure: Use a 2-layer MLP (one hidden layer of perceptrons) that has P perceptrons<br/>
in the first (hidden) layer with smooth-ramp style activation functions (e.g., ISRU, Smooth-ReLU,<br/>
ELU, etc). At the second/output layer use a softmax function to ensure all outputs are positive<br/>
and add up to 1. The best number of perceptrons for your custom problem will be selected using<br/>
cross-validation.<br/>
Generate Data: Using your specified data distribution, generate multiple datasets: Training<br/>
datasets with 100,500,1000,5000,10000 samples and a test dataset with 100000 samples. You<br/>
will use the test dataset only for performance evaluation.<br/>
Theoretically Optimal Classifier: Using the knowledge of your true data pdf, construct the<br/>
minimum-probability-of-error classification rule, apply it on the test dataset, and empirically estimate the probability of error for this theoretically optimal classifier. This provides the aspirational<br/>
performance level for the MLP classfier.<br/>
Model Order Selection: For each of the training sets with different number of samples,<br/>
perform 10-fold cross-validation, using minimum classification error probability as the objective<br/>
function, to select the best number of perceptrons (that is justified by available training data).<br/>
Model Training: For each training set, having identified the best number of perceptrons using<br/>
cross-validation, using maximum likelihood parameter estimation (minimum cross-entropy loss)<br/>
train an MLP using each training set with as many perceptrons as you have identified as optimal<br/>
for that training set. These are your final trained MLP models for class posteriors (possibly each<br/>
with different number of perceptrons and different weights). Make sure to mitigate the chances<br/>
of getting stuck at a local optimum by randomly reinitializing each MLP training routine multiple<br/>
times and getting the highest training-data log-likelihood solution you encounter.<br/>
Performance Assessment: Using each trained MLP as a model for class posteriors, and using<br/>
the MAP decision rule (aiming to minimize the probability of error) classify the samples in the test<br/>
set and for each trained MLP empirically estimate the probability of error.<br/>
Report Process and Results: Describe your process of developing the solution; numerically<br/>
and visually report the test set empirical probability of error estimates for the theoretically opti1<br/>
mal and multiple trained MLP classifiers. For instance show a plot of the empirically estimated<br/>
test P(error) for each trained MLP versus number of training samples used in optimizing it (with<br/>
semilog-x axis), as well as a horizontal line that runs across the plot indicating the empirically<br/>
estimated test P(error) for the theoretically optimal classifier.<br/>
Note: You may use software packages for all aspects of your implementation. Make sure you<br/>
use tools correctly. Explain in your report how you ensured the software tools do exactly what you<br/>
need them to do.<br/>
Question 2 (40%)<br/>
Conduct the following model order selection exercise using 10-fold cross-validation procedure<br/>
and report your procedure and results in a comprehensive, convincing, and rigorous fashion:<br/>
1. Select a Gaussian Mixture Model as the true probability density function for 2-dimensional<br/>
real-valued data synthesis. This GMM will have 4 components with different mean vectors,<br/>
different covariance matrices, and different probability for each Gaussian to be selected as<br/>
the generator for each sample. Specify the true GMM that generates data in a way that has<br/>
two of the Gaussian components overlap significantly (e.g. set the distance between mean<br/>
vectors comparable to the sum of their average covariance matrix eigenvalues).<br/>
2. Generate multiple data sets with independent identically distributed samples using this true<br/>
GMM; these datasets will have respectively 10, 100, 1000 samples.<br/>
3. For each data set, using maximum likelihood parameter estimation principle (e.g. with the<br/>
EM algorithm), within the framework of K-fold (e.g., 10-fold) cross-validation, evaluate<br/>
GMMs with different model orders; specifically evaluate candidate GMMs with 1,2,…,10<br/>
Gaussian components. Note that both model parameter estimation and validation performance measures to be used is log-likelihood of data.<br/>
4. Repeat the experiment multiple times (e.g., at least 100 times) and report your results, indicating the rate at which each of the the six GMM orders get selected for each of the datasets<br/>
you produced. Develop a good way to describe and summarize your experiment results in<br/>
the form of tables/figures.</p>

Contact Email: Contact@assignmentchef.com