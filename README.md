# FREMIC-decoder

© 2026 Andrea Marchese, Pietro Ricci, Peter Saggau and Martí Duocastella. This work is licensed under a Creative Commons Attribution 4.0 International License (https://creativecommons.org/licenses/by/4.0/).
Software used to convert the frequency encoded signals detected from single pixel cameras into images, as described in the work "Scan-less microscopy based on acousto-optic encoded illumination" (Nanophotonics, vol. 13, no. 1, 2024, pp. 63-73, https://www.degruyterbrill.com/document/doi/10.1515/nanoph-2023-0616/html#MLA)

## Getting started

To use this code I recommend to create a new conda environment (for example “FREMIC”)

`conda create --name FREMIC python`

where the required packages should be installed. After switching to the new environment (`conda activate FREMIC`), the other dependencies could be installed with:

`pip install -r requirements.txt`

The file that contains the code to decode the waveform is “export_images_from_waveforms.py”. The decoding can be started by simply executing the file in Python. (check that the parameters are set as you wish).
