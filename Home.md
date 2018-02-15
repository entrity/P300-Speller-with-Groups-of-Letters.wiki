# Strategy : Custom Python Boxes

- (1) Replace `P300 Speller Visualisation`
  - gui flashes rows/cols
  - passes along target/nontarget stims
- (1) Mod `Target Letter Generation`
  - ?
- (3) Replace `Classifier trainer`
  - takes 2 feature vector inputs
  - saves model weights to file
- (4) Replace `P300 Speller Visualisation`
  - 
- (4) Use modd'ed `Target Letter Generation` from (1)


# Strategy : Modding P300 Speller Visualisation

[[Python OVBox]]

[ovpCBoxAlgorithmP300SpellerVisualisation.cpp](https://github.com/entrity/P300-Speller-with-Groups-of-Letters/blob/master/cpp-reference/ovpCBoxAlgorithmP300SpellerVisualisation.cpp) has a `process` function:

1. `m_pStimulusSender = TCPTagging::createStimulusSender();`
1. `m_pStimulusSender->connect("localhost", "15361")`
1. Push `{OVTK_StimulationId_Target,OVTK_StimulationId_NonTarget}` onto a queue
1. Iterate through queue and `m_pStimulusSender->sendStimulation(m_vStimuliQueue[i])`
1. Clear that queue.