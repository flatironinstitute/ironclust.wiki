Automated merging (greedy merging) step
- To disable automated merging based on the waveform similarity, set `maxWavCor=[]`
- Setting `fSave_spkwav=0` will disable automated merging
  - Use this if you don't intend to use IronClust GUI for manual clustering
    - See [[phy interface]] or [[klusters interface]]
  - Disabling waveform saving is recommended if you run out of memory during processing.