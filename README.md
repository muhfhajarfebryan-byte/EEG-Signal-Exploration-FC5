{
  "nbformat": 4,
  "nbformat_minor": 0,
  "metadata": {
    "colab": {
      "provenance": []
    },
    "kernelspec": {
      "name": "python3",
      "display_name": "Python 3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "cells": [
    {
      "cell_type": "markdown",
      "source": [
        "EEG Signal Exploration and Amplitude Analysis\n",
        "\n",
        "Project Overview\n",
        "\n",
        "This project explores an electroencephalography (EEG) recording using Python. The analysis focuses on the FC5 channel and examines its amplitude characteristics through descriptive statistics and data visualization.\n",
        "\n",
        "This project was developed as an independent learning project to build foundational skills in EEG data analysis and scientific programming.\n",
        "\n",
        "Dataset\n",
        "\n",
        "- Dataset: EEG Motor Movement/Imagery Dataset (EEGMMIDB)\n",
        "- Source: PhysioNet\n",
        "- Recording file: S001R06.edf\n",
        "- Number of channels: 64\n",
        "- Number of samples: 20,000\n",
        "- Sampling frequency: 160 Hz\n",
        "- Recording duration: 125 seconds\n",
        "- Selected channel: FC5\n",
        "\n",
        "Dataset source: https://physionet.org/content/eegmmidb/1.0.0/\n",
        "\n",
        "Tools and Libraries\n",
        "\n",
        "- Python\n",
        "- MNE-Python\n",
        "- NumPy\n",
        "- Pandas\n",
        "- Matplotlib\n",
        "\n",
        "Methodology\n",
        "\n",
        "The analysis involved:\n",
        "\n",
        "1. Loading and inspecting the EEG recording.\n",
        "2. Extracting the FC5 channel.\n",
        "3. Converting amplitude values from volts (V) to microvolts (µV).\n",
        "4. Calculating descriptive statistics.\n",
        "5. Identifying potential outliers using the Interquartile Range (IQR) method.\n",
        "6. Visualizing the EEG waveform, amplitude distribution, and boxplot.\n",
        "\n",
        "Key Findings\n",
        "\n",
        "- Mean amplitude: 10.05 µV\n",
        "- Median amplitude: 5.00 µV\n",
        "- Standard deviation: 68.66 µV\n",
        "- Minimum amplitude: −549 µV\n",
        "- Maximum amplitude: 426 µV\n",
        "- Potential outliers: 940 samples (4.7%)\n",
        "\n",
        "Limitations\n",
        "\n",
        "This project focuses on a single EEG channel and basic amplitude-based analysis. No filtering, artifact removal, or frequency-domain analysis was performed. Therefore, the findings are limited to descriptive observations of the recorded signal.\n",
        "\n",
        "Author\n",
        "\n",
        "Muh. Fhajar Febryan\n",
        "\n",
        "Educational Background: International Relations, Universitas Muhammadiyah Kalimantan Timur (UMKT)\n",
        "\n",
        "Project Type: Independent Learning Project"
      ],
      "metadata": {
        "id": "ah0frWD0jmGp"
      }
    }
  ]
}