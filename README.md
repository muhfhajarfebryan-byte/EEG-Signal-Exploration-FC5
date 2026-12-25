EEG Signal Exploration and Amplitude Analysis

Project Overview

This project explores an electroencephalography (EEG) recording using Python. The analysis focuses on the FC5 channel and examines its amplitude characteristics through descriptive statistics and data visualization.

This project was developed as an independent learning project to build foundational skills in EEG data analysis and scientific programming.

Dataset

- Dataset: EEG Motor Movement/Imagery Dataset (EEGMMIDB)
- Source: PhysioNet
- Recording file: S001R06.edf
- Number of channels: 64
- Number of samples: 20,000
- Sampling frequency: 160 Hz
- Recording duration: 125 seconds
- Selected channel: FC5

Dataset source: https://physionet.org/content/eegmmidb/1.0.0/

Tools and Libraries

- Python
- MNE-Python
- NumPy
- Pandas
- Matplotlib

Methodology

1. Loading and inspecting the EEG recording.
2. Extracting the FC5 channel.
3. Converting amplitude values from volts (V) to microvolts (µV).
4. Calculating descriptive statistics.
5. Identifying potential outliers using the IQR method.
6. Visualizing the waveform, amplitude distribution, and boxplot.

Key Findings

- Mean amplitude: 10.05 µV
- Median amplitude: 5.00 µV
- Standard deviation: 68.66 µV
- Minimum amplitude: −549 µV
- Maximum amplitude: 426 µV
- Potential outliers: 940 samples (4.7%)

Limitations

This project focuses on a single EEG channel and basic amplitude analysis. No filtering, artifact removal, or frequency-domain analysis was performed. Therefore, the findings are limited to descriptive observations of the recorded signal.

Author

Muh. Fhajar Febryan

Educational Background: International Relations, Universitas Muhammadiyah Kalimantan Timur (UMKT)

Project Type: Independent Learning Project

Date: December 2026
