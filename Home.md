[[Python OVBox]]

[ovpCBoxAlgorithmP300SpellerVisualisation.cpp](https://github.com/entrity/P300-Speller-with-Groups-of-Letters/blob/master/cpp-reference/ovpCBoxAlgorithmP300SpellerVisualisation.cpp) has a `process` function:

1. `m_pStimulusSender = TCPTagging::createStimulusSender();`
1. `m_pStimulusSender->connect("localhost", "15361")`
1. Push `{OVTK_StimulationId_Target,OVTK_StimulationId_NonTarget}` onto a queue
1. Iterate through queue and `m_pStimulusSender->sendStimulation(m_vStimuliQueue[i])`
1. Clear that queue.