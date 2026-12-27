# References

Papers for our project paper. Every entry has the title, authors, year, journal, DOI link and one line on what it found.
Title, authors and year were taken from the Crossref record of each DOI (checked 26 Dec 2026).

## Predicting resistance from genomes with machine learning

1. **Prediction of antibiotic resistance in Escherichia coli from large-scale pan-genome data.** Moradigaravand D, Palm M, Farewell A et al. (2018). *PLOS Computational Biology*. [doi:10.1371/journal.pcbi.1006258](https://doi.org/10.1371/journal.pcbi.1006258)  
   Machine learning on the gene content of 1,936 *E. coli* genomes predicted resistance to 11 antibiotics; gradient boosted trees gave the best results.

2. **A pan-genome-based machine learning approach for predicting antimicrobial resistance activities of the *Escherichia coli* strains.** Her HL, Wu YW (2018). *Bioinformatics*. [doi:10.1093/bioinformatics/bty276](https://doi.org/10.1093/bioinformatics/bty276)  
   Resistance genes in the accessory part of the *E. coli* pan-genome predicted resistance best, and a subset of genes picked by a genetic algorithm did better still.

3. **Evaluation of Machine Learning and Rules-Based Approaches for Predicting Antimicrobial Resistance Profiles in Gram-negative Bacilli from Whole Genome Sequence Data.** Pesesky MW, Hussain T, Wallace M et al. (2016). *Frontiers in Microbiology*. [doi:10.3389/fmicb.2016.01887](https://doi.org/10.3389/fmicb.2016.01887)  
   On Gram-negative bacilli, a rules-based method and a machine learning method agreed with the lab result about equally often (around 90%).

4. **Predictive computational phenotyping and biomarker discovery using reference-free genome comparisons.** Drouin A, Giguère S, Déraspe M et al. (2016). *BMC Genomics*. [doi:10.1186/s12864-016-2889-6](https://doi.org/10.1186/s12864-016-2889-6)  
   A Set Covering Machine trained on k-mers gave very short, readable rules that still predicted resistance well in several species.

5. **Interpretable genotype-to-phenotype classifiers with performance guarantees.** Drouin A, Letarte G, Raymond F et al. (2019). *Scientific Reports*. [doi:10.1038/s41598-019-40561-2](https://doi.org/10.1038/s41598-019-40561-2)  
   Rule-based learners on k-mers gave highly accurate and readable models for 12 species and 56 antibiotics, and the rules pointed to known resistance mechanisms.

6. **Antimicrobial Resistance Prediction in PATRIC and RAST.** Davis JJ, Boisvert S, Brettin T et al. (2016). *Scientific Reports*. [doi:10.1038/srep27930](https://doi.org/10.1038/srep27930)  
   AdaBoost classifiers on k-mers, built into the PATRIC database, predicted resistance in several pathogens with accuracies between 88% and 99%.

7. **Developing an in silico minimum inhibitory concentration panel test for Klebsiella pneumoniae.** Nguyen M, Brettin T, Long SW et al. (2018). *Scientific Reports*. [doi:10.1038/s41598-017-18972-w](https://doi.org/10.1038/s41598-017-18972-w)  
   XGBoost on k-mers predicted the MIC of 20 antibiotics for *Klebsiella pneumoniae*; 92% of predictions were within one two-fold dilution of the lab value.

8. **Using Machine Learning To Predict Antimicrobial MICs and Associated Genomic Features for Nontyphoidal *Salmonella*.** Nguyen M, Long SW, McDermott PF et al. (2019). *Journal of Clinical Microbiology*. [doi:10.1128/jcm.01260-18](https://doi.org/10.1128/jcm.01260-18)  
   The same k-mer and XGBoost approach predicted MICs for more than 5,000 *Salmonella* genomes, without using any known resistance gene list.

9. **Machine learning with random subspace ensembles identifies antimicrobial resistance determinants from pan-genomes of three pathogens.** Hyun JC, Kavvas ES, Monk JM et al. (2020). *PLOS Computational Biology*. [doi:10.1371/journal.pcbi.1007608](https://doi.org/10.1371/journal.pcbi.1007608)  
   Ensembles of SVMs on random gene subsets picked out known resistance genes from pan-genomes better than standard association tests.

10. **Prediction of antimicrobial resistance based on whole-genome sequencing and machine learning.** Ren Y, Chakraborty T, Doijad S et al. (2022). *Bioinformatics*. [doi:10.1093/bioinformatics/btab681](https://doi.org/10.1093/bioinformatics/btab681)  
   Logistic regression, SVM, random forest and a CNN were compared on *E. coli* genomes for four antibiotics; random forest and the CNN did better, with AUC up to 0.96.

11. **Predicting antimicrobial resistance in Pseudomonas aeruginosa with machine learning‐enabled molecular diagnostics.** Khaledi A, Weimann A, Schniederjans M et al. (2020). *EMBO Molecular Medicine*. [doi:10.15252/emmm.201910264](https://doi.org/10.15252/emmm.201910264)  
   For *Pseudomonas aeruginosa*, adding gene expression data to gene presence improved resistance prediction for three of the four drugs tested.

12. **Machine learning and structural analysis of Mycobacterium tuberculosis pan-genome identifies genetic signatures of antibiotic resistance.** Kavvas ES, Catoiu E, Mih N et al. (2018). *Nature Communications*. [doi:10.1038/s41467-018-06634-y](https://doi.org/10.1038/s41467-018-06634-y)  
   An SVM on the *M. tuberculosis* pan-genome recovered known resistance genes and suggested new candidate ones.

13. **Predicting Phenotypic Polymyxin Resistance in Klebsiella pneumoniae through Machine Learning Analysis of Genomic Data.** Macesic N, Bear Don’t Walk OJ, Pe’er I et al. (2020). *mSystems*. [doi:10.1128/msystems.00656-19](https://doi.org/10.1128/msystems.00656-19)  
   Machine learning on *K. pneumoniae* genomes predicted polymyxin resistance better than a rule based on known resistance genes.

14. **Evaluation of parameters affecting performance and reliability of machine learning-based antibiotic susceptibility testing from whole genome sequencing data.** Hicks AL, Wheeler N, Sánchez-Busó L et al. (2019). *PLOS Computational Biology*. [doi:10.1371/journal.pcbi.1007349](https://doi.org/10.1371/journal.pcbi.1007349)  
   Performance of genome-based resistance models changed a lot with the drug, the species and how the isolates were sampled, so one dataset can mislead.

15. **DeepARG: a deep learning approach for predicting antibiotic resistance genes from metagenomic data.** Arango-Argoty G, Garner E, Pruden A et al. (2018). *Microbiome*. [doi:10.1186/s40168-018-0401-z](https://doi.org/10.1186/s40168-018-0401-z)  
   A deep learning model found antibiotic resistance genes in metagenomic data with higher recall than the usual best-hit search.

## Reviews and guidance on genome-based susceptibility testing

16. **Machine Learning for Antimicrobial Resistance Prediction: Current Practice, Limitations, and Clinical Perspective.** Kim JI, Maguire F, Tsang KK et al. (2022). *Clinical Microbiology Reviews*. [doi:10.1128/cmr.00179-21](https://doi.org/10.1128/cmr.00179-21)  
   Review of machine learning for resistance prediction; the main limits are biased data, population structure and missing external validation.

17. **Genome-Based Prediction of Bacterial Antibiotic Resistance.** Su M, Satola SW, Read TD (2019). *Journal of Clinical Microbiology*. [doi:10.1128/jcm.01405-18](https://doi.org/10.1128/jcm.01405-18)  
   Review comparing rule-based and model-based ways of predicting resistance from a genome, with the strengths and weak points of each.

18. **The role of whole genome sequencing in antimicrobial susceptibility testing of bacteria: report from the EUCAST Subcommittee.** Ellington M, Ekelund O, Aarestrup F et al. (2017). *Clinical Microbiology and Infection*. [doi:10.1016/j.cmi.2016.11.012](https://doi.org/10.1016/j.cmi.2016.11.012)  
   EUCAST report: for most bacteria the evidence was not yet strong enough to use genome sequencing alone for clinical susceptibility decisions.

19. **Large-scale assessment of antimicrobial resistance marker databases for genetic phenotype prediction: a systematic review.** Mahfouz N, Ferreira I, Beisken S et al. (2020). *Journal of Antimicrobial Chemotherapy*. [doi:10.1093/jac/dkaa257](https://doi.org/10.1093/jac/dkaa257)  
   Systematic review of resistance gene databases: how well genes predict the phenotype depends on the database, the species and the antibiotic.

## Rule-based prediction from known resistance genes (the baseline we compare with)

20. **Predicting antimicrobial susceptibilities for Escherichia coli and Klebsiella pneumoniae isolates using whole genomic sequence data.** Stoesser N, Batty EM, Eyre DW et al. (2013). *Journal of Antimicrobial Chemotherapy*. [doi:10.1093/jac/dkt180](https://doi.org/10.1093/jac/dkt180)  
   For *E. coli* and *K. pneumoniae*, looking up known resistance genes in the genome predicted the lab phenotype with sensitivity 96% and specificity 97%.

21. **WGS accurately predicts antimicrobial resistance in *Escherichia coli*.** Tyson GH, McDermott PF, Li C et al. (2015). *Journal of Antimicrobial Chemotherapy*. [doi:10.1093/jac/dkv186](https://doi.org/10.1093/jac/dkv186)  
   In *E. coli*, the resistance genes found by sequencing matched the measured phenotype in the large majority of isolate-drug pairs.

22. **Rapid antibiotic-resistance predictions from genome sequence data for Staphylococcus aureus and Mycobacterium tuberculosis.** Bradley P, Gordon NC, Walker TM et al. (2015). *Nature Communications*. [doi:10.1038/ncomms10063](https://doi.org/10.1038/ncomms10063)  
   The Mykrobe tool predicted resistance for *S. aureus* and *M. tuberculosis* directly from raw sequence reads within minutes.

## Resistance gene databases and tools (where our gene features come from)

23. **Validating the AMRFinder Tool and Resistance Gene Database by Using Antimicrobial Resistance Genotype-Phenotype Correlations in a Collection of Isolates.** Feldgarden M, Brover V, Haft DH et al. (2019). *Antimicrobial Agents and Chemotherapy*. [doi:10.1128/aac.00483-19](https://doi.org/10.1128/aac.00483-19)  
   Introduced AMRFinder and its gene database; predicted genes agreed with the lab phenotype in about 98% of tests.

24. **AMRFinderPlus and the Reference Gene Catalog facilitate examination of the genomic links among antimicrobial resistance, stress response, and virulence.** Feldgarden M, Brover V, Gonzalez-Escalona N et al. (2021). *Scientific Reports*. [doi:10.1038/s41598-021-91456-0](https://doi.org/10.1038/s41598-021-91456-0)  
   AMRFinderPlus added point mutations, stress and virulence genes; it is the tool behind the gene calls in NCBI Pathogen Detection.

25. **Identification of acquired antimicrobial resistance genes.** Zankari E, Hasman H, Cosentino S et al. (2012). *Journal of Antimicrobial Chemotherapy*. [doi:10.1093/jac/dks261](https://doi.org/10.1093/jac/dks261)  
   Introduced ResFinder, a web tool that finds acquired resistance genes in whole-genome data.

26. **ResFinder 4.0 for predictions of phenotypes from genotypes.** Bortolaia V, Kaas RS, Ruppe E et al. (2020). *Journal of Antimicrobial Chemotherapy*. [doi:10.1093/jac/dkaa345](https://doi.org/10.1093/jac/dkaa345)  
   ResFinder 4.0 turns the detected genes and mutations into a predicted phenotype for each antibiotic.

27. **CARD 2020: antibiotic resistome surveillance with the comprehensive antibiotic resistance database.** Alcock BP, Raphenya AR, Lau TTY et al. (2019). *Nucleic Acids Research*. [doi:10.1093/nar/gkz935](https://doi.org/10.1093/nar/gkz935)  
   Describes the CARD database of resistance genes and its Resistance Gene Identifier tool.

## Beta-lactam resistance biology (why cefazolin is hard to predict)

28. **AmpC β-Lactamases.** Jacoby GA (2009). *Clinical Microbiology Reviews*. [doi:10.1128/cmr.00036-08](https://doi.org/10.1128/cmr.00036-08)  
   Review of AmpC beta-lactamases: they give resistance to cefazolin, and in *E. coli* the level depends on how strongly the chromosomal gene is expressed.

29. **β-Lactams and β-Lactamase Inhibitors: An Overview.** Bush K, Bradford PA (2016). *Cold Spring Harbor Perspectives in Medicine*. [doi:10.1101/cshperspect.a025247](https://doi.org/10.1101/cshperspect.a025247)  
   Overview of the beta-lactam drugs and the classes of beta-lactamase enzymes that break them down.

30. **Extended-spectrum β-lactamase-producing Enterobacteriaceae: an emerging public-health concern.** Pitout JD, Laupland KB (2008). *The Lancet Infectious Diseases*. [doi:10.1016/s1473-3099(08)70041-0](https://doi.org/10.1016/s1473-3099(08)70041-0)  
   ESBL-producing bacteria, mainly *E. coli* with CTX-M enzymes, spread from hospitals into the community, often in urinary infections.

31. **The CTX-M β-lactamase pandemic.** Cantón R, Coque TM (2006). *Current Opinion in Microbiology*. [doi:10.1016/j.mib.2006.08.011](https://doi.org/10.1016/j.mib.2006.08.011)  
   CTX-M enzymes became the most common ESBL type worldwide.

32. **Global burden of bacterial antimicrobial resistance in 2019: a systematic analysis.** Murray CJL, Ikuta KS, Sharara F et al. (2022). *The Lancet*. [doi:10.1016/s0140-6736(21)02724-0](https://doi.org/10.1016/s0140-6736(21)02724-0)  
   About 1.27 million deaths in 2019 were directly caused by bacterial resistance, and *E. coli* was the leading pathogen.

## Machine learning methods used in the notebooks

33. **Nearest neighbor pattern classification.** Cover T, Hart P (1967). *IEEE Transactions on Information Theory*. [doi:10.1109/tit.1967.1053964](https://doi.org/10.1109/tit.1967.1053964)  
   The nearest neighbour rule: with enough data its error is at most twice the best possible (Bayes) error.

34. **On the Optimality of the Simple Bayesian Classifier under Zero-One Loss.** Domingos P, Pazzani M (1997). *Machine Learning*. [doi:10.1023/a:1007413511361](https://doi.org/10.1023/a:1007413511361)  
   Naive Bayes can still classify well when its independence assumption is wrong, because only the ranking of the classes has to be right.

35. **Random Forests.** Breiman L (2001). *Machine Learning*. [doi:10.1023/a:1010933404324](https://doi.org/10.1023/a:1010933404324)  
   Introduced random forests: many trees on random samples and random feature subsets, averaged together.

36. **Greedy function approximation: A gradient boosting machine.** Friedman JH (2001). *The Annals of Statistics*. [doi:10.1214/aos/1013203451](https://doi.org/10.1214/aos/1013203451)  
   Introduced gradient boosting, which adds small trees one after another, each correcting the errors of the previous ones.

37. **XGBoost.** Chen T, Guestrin C (2016). *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*. [doi:10.1145/2939672.2939785](https://doi.org/10.1145/2939672.2939785)  
   Describes XGBoost, a fast and regularised implementation of gradient boosted trees.

38. **Support-vector networks.** Cortes C, Vapnik V (1995). *Machine Learning*. [doi:10.1007/bf00994018](https://doi.org/10.1007/bf00994018)  
   Introduced the support vector machine with soft margins.

39. **SMOTE: Synthetic Minority Over-sampling Technique.** Chawla NV, Bowyer KW, Hall LO et al. (2002). *Journal of Artificial Intelligence Research*. [doi:10.1613/jair.953](https://doi.org/10.1613/jair.953)  
   Introduced SMOTE, which balances classes by creating synthetic minority examples; the paper also describes the SMOTE-N variant for nominal features.

40. **From local explanations to global understanding with explainable AI for trees.** Lundberg SM, Erion G, Chen H et al. (2020). *Nature Machine Intelligence*. [doi:10.1038/s42256-019-0138-9](https://doi.org/10.1038/s42256-019-0138-9)  
   TreeSHAP gives exact SHAP values for tree models, so each prediction can be split into contributions of single features.

## Evaluation and avoiding leakage

41. **Selection bias in gene extraction on the basis of microarray gene-expression data.** Ambroise C, McLachlan GJ (2002). *Proceedings of the National Academy of Sciences*. [doi:10.1073/pnas.102102699](https://doi.org/10.1073/pnas.102102699)  
   If genes are selected on all the data before cross-validation, the error estimate is far too optimistic; selection has to be repeated inside each fold.

42. **Bias in error estimation when using cross-validation for model selection.** Varma S, Simon R (2006). *BMC Bioinformatics*. [doi:10.1186/1471-2105-7-91](https://doi.org/10.1186/1471-2105-7-91)  
   Using the same cross-validation to tune a model and to report its error gives a biased estimate; nested cross-validation removes most of the bias.

43. **The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets.** Saito T, Rehmsmeier M (2015). *PLOS ONE*. [doi:10.1371/journal.pone.0118432](https://doi.org/10.1371/journal.pone.0118432)  
   With imbalanced classes the precision-recall curve shows performance more honestly than the ROC curve.

44. **Comparing the Areas under Two or More Correlated Receiver Operating Characteristic Curves: A Nonparametric Approach.** DeLong ER, DeLong DM, Clarke-Pearson DL (1988). *Biometrics*. [doi:10.2307/2531595](https://doi.org/10.2307/2531595)  
   The DeLong test: a way to compare the ROC AUC of two models measured on the same cases.

## Clinical error rates and comparing two classifiers

45. **CLSI Methods Development and Standardization Working Group Best Practices for Evaluation of Antimicrobial Susceptibility Tests.** Humphries RM, Ambler J, Mitchell SL, Castanheira M, Dingle T, Hindler JA, Koeth L, Sei K, Hardy D (2018). *Journal of Clinical Microbiology*. [doi:10.1128/JCM.01934-17](https://doi.org/10.1128/JCM.01934-17)  
   Defines the error terms we use: a very major error is a resistant isolate reported susceptible and a major error is a susceptible isolate reported resistant; acceptable rates are under 3% for each, and very major errors count as the most serious because they mean false susceptibility. (An erratum exists: [doi:10.1128/jcm.00739-23](https://doi.org/10.1128/jcm.00739-23), *J Clin Microbiol* 61(10), 2023.)

46. **Note on the Sampling Error of the Difference Between Correlated Proportions or Percentages.** McNemar Q (1947). *Psychometrika*. [doi:10.1007/BF02295996](https://doi.org/10.1007/BF02295996)  
   The McNemar test: compares two classifiers judged on the same cases, using only the cases where they disagree.

47. **The McNemar test for binary matched-pairs data: mid-p and asymptotic are better than exact conditional.** Fagerland MW, Lydersen S, Laake P (2013). *BMC Medical Research Methodology*. [doi:10.1186/1471-2288-13-91](https://doi.org/10.1186/1471-2288-13-91)  
   Shows the exact conditional McNemar test is too conservative on small numbers of discordant pairs, and recommends the mid-p variant instead, which is what notebook 08 uses.
