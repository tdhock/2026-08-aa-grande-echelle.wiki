SVP écrire vos noms + utilisateur github + choix ici. (date limite en cours jeudi 26 nov)

* svp ne pas choisir le même Learner que quelqu’un d’autre.
* fonction R devrait déjà exister dans un package R (vous allez seulement créer l’interface pour mlr3), Rechercher sur https://www.r-pkg.org/ 
* svp ne pas choisir une fonction qui existe déjà sur
  * https://mlr-org.com/learners.html (version production de mlr3) 
  * ni sur https://mlr3extralearners.mlr-org.com/dev/articles/learner_status.html (version développement)
* Learner est un nom pour le Learner que vous proposer de créer.
  * LearnerRegrTonNomIci pour régression
  * LearnerClassifTonNomIci pour classification

Créer une ligne pour votre projet dans le tableau ci-dessous.

| Noms+github | choix de package | fonction R | Learner |
| --- | --- | --- | --- |
| [Dan Agyapong](https://github.com/EngineerDanny) | fuser | [`fuser::fusedL2DescentGLMNet()`](https://github.com/EngineerDanny/fuser/blob/master/R/l2_fusion.R#L210) | LearnerRegrFuser |
| [Aymane Aboulhouda](https://github.com/AymaneJoestar/mlr3L0Learn) | L0Learn | [`L0Learn::L0Learn.cvfit()`](https://github.com/hazimehh/L0Learn) | LearnerRegrL0Learn |
| [Jules Ponssard](https://github.com/JulesPonssard/LearnerRegrQuantile) | quantregForest | [`LearnerRegrQuantregForest::LearnerRegrQuantregForest()`](https://github.com/cran/quantregForest) | LearnerRegrQuantregForest|
| [Gabor VERDIER](https://github.com/gaborverdier/mlr3tree) | tree | [`tree::tree()`](https://github.com/cran/tree) | LearnerClassifTree |
| [Jordan Pawa](https://github.com/JKPawa/grflearner) | grf | [`grf::probability_forest()`](https://github.com/grf-labs/grf) | LearnerClassifGrf |
| [Jacob Tremblay](https://github.com/jacobtremb/mlr3rlm) | MASS | [`MASS::rlm()`](https://github.com/cran/MASS) | LearnerRegrRlm |
| [Juanel Walop](https://github.com/Juuanel/mlr3hdda) | HDclassif | [`HDclassif::hdda()`](https://github.com/cran/HDclassif) | LearnerClassifHDDA |
| [Ahmed Qais](https://github.com/ahmedqa3/mlr3bagging) | ipred | [`ipred::bagging()`](https://github.com/cran/ipred) | LearnerClassifBagging |
| [Julien Bougues](https://github.com/Pat0beur) | elmNNRcpp | [`elmNNRcpp::elm()`](https://github.com/cran/elmNNRcpp) | LearnerClassifElm |
| [Adam Guerrouani](https://github.com/AdamG-wizz/mlr3lmrob) | robustbase | [`robustbase::lmrob()`](https://github.com/cran/robustbase) | LearnerRegrLmrob | 
| [Anas Benchikhi](https://github.com/anasben0/MLR3-arulesCBA) | arulesCBA | [`arulesCBA::CBA()`](https://github.com/cran/arulesCBA) | LearnerClassifCBA |