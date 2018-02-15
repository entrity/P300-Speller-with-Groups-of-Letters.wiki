# Strategy : Custom Python Boxes

- (1) Replace `P300 Speller Visualisation`
  - gui flashes rows/cols
  - passes along target/nontarget stims
- (1) Mod `Target Letter Generation`
  - ?
- (3) Replace `Classifier trainer`
  - takes 2 feature vector inputs
  - saves model weights to file
- (4) Replace `P300 Speller Visualisation`, `Classifier processor`, and `P300 accumulator`
  - Inputs: {feature vector, stims from P300 Speller Stimulator and from Target Letter Generation}
- (4) Use modd'ed `Target Letter Generation` from (1)

## 1.Visualisation

Gets stims from P300 Speller Stimulator and from Target Letter Generation. Shows initial view. Forwards target/nontarget stims.

## 1.Target Letter Generation

Randomly chooses one of the quadrants. Informs the Visualization which quadrant was chosen.

## 3.Classifier Trainer

Syncs up feature vectors with stims. Passes them to lda. Saves coefficients to a file.

## 4.Target Letter Generation

Has a sentence that it's trying to spell. Sends visualisation a stim to indicate the row and column that correspond to the target. (It sends only 1 per target.

# Strategy : Modding P300 Speller Visualisation

[[Python OVBox]]

[ovpCBoxAlgorithmP300SpellerVisualisation.cpp](https://github.com/entrity/P300-Speller-with-Groups-of-Letters/blob/master/cpp-reference/ovpCBoxAlgorithmP300SpellerVisualisation.cpp) has a `process` function:

1. `m_pStimulusSender = TCPTagging::createStimulusSender();`
1. `m_pStimulusSender->connect("localhost", "15361")`
1. Push `{OVTK_StimulationId_Target,OVTK_StimulationId_NonTarget}` onto a queue
1. Iterate through queue and `m_pStimulusSender->sendStimulation(m_vStimuliQueue[i])`
1. Clear that queue.