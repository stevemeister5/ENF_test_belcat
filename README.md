# Electrical Network Frequency (ENF) Analysis - Proof of Concept

This project demonstrates a comprehensive proof-of-concept for Electrical Network Frequency (ENF) analysis, a forensic technique used to verify the authenticity and timestamp of audio recordings.

## Overview

ENF analysis exploits the fact that electrical power grids operate at a nominal frequency (50 Hz in Europe/Asia, 60 Hz in Americas) with small fluctuations (+/- 0.5 Hz) that create a unique temporal signature. This signature can be extracted from audio recordings and matched against reference databases.

## Features Demonstrated

### 1. ENF Extraction from Audio
- **Bandpass Filtering**: Isolate the ENF band (49.5-50.5 Hz for 50Hz grids)
- **STFT Analysis**: Short-Time Fourier Transform for frequency estimation
- **Peak Detection**: Sub-bin accuracy using parabolic interpolation
- **Confidence Scoring**: Signal quality assessment

### 2. Cross-Correlation Matching (Chrono-Location)
- **Reference Database**: Simulated grid frequency patterns for different regions
- **Pattern Matching**: Cross-correlation to find temporal alignment
- **Region Identification**: Distinguish between different electrical grids
- **Timestamp Estimation**: Determine when a recording was made

### 3. Audio Tampering Detection
- **Discontinuity Analysis**: Detect abrupt changes in ENF continuity
- **Statistical Anomaly Detection**: Identify unnatural patterns
- **Reference Deviation**: Compare against expected grid behavior
- **Suspicious Region Identification**: Pinpoint potential edit points

### 4. Security Assessment
- **ENF Spoofing**: Demonstrate injection of fake ENF patterns
- **ENF Removal**: Show how notch filtering can defeat analysis
- **Source Deanonymization**: Analyze location information leakage
- **Database Integrity**: Assess poisoning attack risks

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Launch the Jupyter notebook:

```bash
jupyter notebook enf_analysis_demo.ipynb
```

Run all cells to see the complete demonstration including:
- Synthetic audio generation with embedded ENF
- ENF extraction and visualization
- Chrono-location matching against reference databases
- Tampering detection on authentic vs. manipulated audio
- Security vulnerability demonstrations

## Key Components

### ENFExtractor Class
Handles the complete ENF extraction pipeline from raw audio to frequency contour.

### GridFrequencyDatabase Class
Simulates reference ENF databases for different grid regions (EU, UK, US).

### ENFMatcher Class
Performs cross-correlation matching between extracted ENF and reference patterns.

### TamperingDetector Class
Analyzes ENF continuity and compares against references to detect manipulation.

### ENFSecurityAnalysis Class
Demonstrates and assesses security vulnerabilities in ENF-based forensics.

## Security Considerations

This PoC reveals several critical vulnerabilities:

1. **ENF Spoofing (HIGH RISK)**: Attackers with database access can inject arbitrary patterns
2. **Database Poisoning (HIGH RISK)**: Compromised reference data undermines the entire system
3. **ENF Removal (MEDIUM RISK)**: Notch filtering can defeat analysis (may leave artifacts)
4. **Source Deanonymization (MEDIUM RISK)**: ENF statistics leak location information

## Limitations

- Uses synthetic data for demonstration; real applications require certified reference databases
- Simplified grid models; actual grids have complex interconnection patterns
- Does not account for all counter-forensic techniques

## Real-World Applications

ENF analysis has been used in:
- Criminal investigations (establishing recording authenticity)
- Copyright disputes (proving creation timestamps)
- Intelligence verification
- Journalistic source protection

## References

- Cooper, A. J. (2008). "The Electric Network Frequency (ENF) as an aid to authenticating forensic digital audio recordings"
- Grigoras, C. (2005). "Digital audio recording analysis"  
- Huijbregtse, M., & Geradts, Z. (2009). "Using the ENF Criterion for Determining the Time of Recording of Short Digital Audio Recordings"

## Disclaimer

This is a proof-of-concept for educational and research purposes. Real-world forensic analysis requires:
- High-quality reference databases from certified sources (power utilities)
- Proper chain of custody procedures
- Validation against multiple independent sources
- Expert interpretation of results
