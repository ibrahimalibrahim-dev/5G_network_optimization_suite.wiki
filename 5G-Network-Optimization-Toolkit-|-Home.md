
![image](https://github.com/EngrIbrahimAdnan/5G_network_optimization_suite/assets/123921774/77943208-f5a1-4ad8-bd96-03fe62864572)


## Introduction

This wiki presents a detailed analysis of fundamental 5G parameters and their implications for network optimization. The focus is on mathematical models used to estimate the data transfer rate (throughput) in 5G New Radio (NR) systems. These models are essential for evaluating whether the current network parameters, such as the number of 5G base stations, modulation schemes, and bandwidth ranges, are adequate or need reconsideration.

## Agenda

This wiki covers the following topics:
1. **Introduction to 5G throughput calculation**
2. **Calculation of cell and single-user throughput**
3. **Path loss calculation and its implications**
4. **Determination of the radius and coverage area for a 5G base station**
5. **Estimation of the number of required 5G base stations in a cluster**

## Introduction to 5G Throughput Calculation

To determine the number of 5G base stations required in a specific region, the initial step involves calculating the throughput rate, which is interchangeable with the data rate. This process includes both uplink and downlink portions, known as Time Division Duplexing (TDD) mode. Although the source paper does not detail the separation of uplink and downlink rates, this wiki will address this gap.

## Data Rate Calculation

The data rate is calculated using the following formula:

$$
\text{Data Rate (Mbps)} = 10^{-6} \cdot \sum_{j=1}^{J} \left( v_{\text{Layers}}^{(j)} \cdot Q_{m}^{(j)} \cdot f^{(j)} \cdot R_{\text{max}} \cdot \frac{N_{\text{PRB}}^{\text{BW}(j), \mu} \cdot 12}{T_{s}^{\mu}} \cdot (1 - \text{OH}^{(j)}) \right)
$$

where the first constant \(10^{-6}\) is to convert the data rate into Mbps. Each following section will be dedicated to a single variable.

### Variables

- $\sum_{j=1}^{J}$: Sums all subcarriers where $J$ refers to the size of the subcarriers.
- $v_{\text{Layers}}^{(j)}$: Refers to the number of layers (i.e., transmitters). The paper selects 4.
- $Q_{m}^{(j)}$: Refers to the type of modulation scheme selected (i.e., 2-QPSK, 4-16 QAM, 6-64 QAM, 8-256 QAM, ...). The paper chooses 256 QAM.
- $f^{(j)}$: Scaling factor (varies from 0.4, 0.75, 0.8, 1). The paper selects 1.
- $R_{\text{max}}$: Value depends on the encoding type of 3GPP 38.212 and 3GPP 38.214. (For LDPC code, the maximum number is 948/1024 = 0.92578125, which is what the paper selects)
- $\text{BW}^{(j)}$: Bandwidth (MHz), should be selected with frequency band and $\mu(i)$ configuration.
- $N_{\text{PRB}}^{\text{BW}(j), \mu}$: The maximum number of PRBs for the selected $\text{BW}^{(j)}$, $\text{FR}(j)$, and $\mu(j)$.
- $\text{OH}^{(j)}$: Header for control channels.
- $T_{s}^{\mu}$: Average duration of the OFDM symbol in the subframe for the value $\mu(j)$ for the normal cyclic prefix, calculated as follows:

$$
T_{s}^{\mu} = \frac{10^{-6}}{14 \cdot 2^{\mu}}
$$

![image](https://github.com/EngrIbrahimAdnan/5G_network_optimization_suite/assets/123921774/81ff6098-d832-4097-9e54-4b697e622b0d)

To obtain the downlink portion of the Throughput rate, we can find it as follows:

$$
\text{Downlink Throughput Rate (Mbps)} = \text{Throughput Rate} \cdot (1 - \frac{2}{14})
$$

Similarly, the uplink portion of the Throughput rate is found as follows:

$$
\text{Uplink Throughput Rate (Mbps)} = \text{Throughput Rate} \cdot (1 - \frac{11}{14})
$$

To obtain the downlink Throughput rate for a single user, we can find it as follows:

$$
\text{Downlink Throughput Rate for single user (Mbps)} = \frac{\text{Downlink Throughput Rate}}{\text{Total number of users in cell}} \cdot C
$$

Similarly, the uplink Throughput rate for a single user is found as follows:

$$
\text{Uplink Throughput Rate for single user (Mbps)} = \frac{\text{Uplink Throughput Rate}}{\text{Total number of users in cell}} \cdot C
$$

C is a constant depending on the arbitrary number of active users in that cell.

Assuming the area of a single 5G base station is circular, the coverage area of a 5G cell can be calculated as
follows:

$$
C_{a} = πr^2
$$

To calculate the total number of 5G base stations required for a given cluster surface area, it is calculated as follows:

$$
\text{5G gNodeB} = \frac{S_{a}}{C_{a}} 
$$

Where $S_{a}$ is the surface area of a cluster

## Cell and Single-User Throughput Calculation

To calculate the throughput for a single user, it is necessary to know the total number of users in a base station and their data usage ratio, as users typically do not use the maximum allocated data simultaneously. This step is crucial for network planning and resource allocation.

## Path Loss Calculation

Path loss calculation is critical for assessing the channel status. This involves determining the radio link received at the receiver, taking into account losses and gains. The link is deemed acceptable if it falls within a specific gain range, known as the reception sensitivity of the user equipment.

## Radius and Coverage Area of a 5G Base Station

Using the calculated path loss, the radius of a single 5G base station can be determined, assuming the cell is circular. Subsequently, the coverage area for a single base station is calculated. This forms the basis for estimating the number of required base stations in a cluster.

## Estimation of Required Base Stations

Although the original paper provides a complex method for this calculation, this wiki simplifies the process by assuming the radius of the coverage cell. This assumption allows for a more straightforward estimation of the number of required base stations in a cluster.

## Bandwidth Configuration and Throughput Rate Calculation

The bandwidth configuration according to version 15.2 of Release 15 is crucial for determining the maximum physical resource blocks for transmission. For this analysis, the numerology selected is 1, and the subcarrier spacing is 30 kHz.

The throughput rate is initially calculated in TDD mode, summing the uplink and downlink. Specific formulas are used to separate these rates. The paper’s graphs show throughput rates across various bandwidth frequencies, which are individually analyzed for both downlink and uplink rates.

## Single-User Throughput Analysis

The paper assumes a data usage ratio of 1:10 and a total user number of 100. Under these assumptions, the throughput for a single user is one-tenth of the cell's throughput. This relationship is illustrated using specific examples and graphs.

## Coverage Area and Number of Base Stations

An example calculation demonstrates the determination of the coverage area and the number of base stations needed for a cluster. Given a coverage radius of 214 meters and cluster sides of 2 kilometers, the required number of base stations is calculated by comparing the coverage area with the cluster's surface area.

## MATLAB Live Script Implementation

A MATLAB live script has been developed to summarize the calculations discussed in this wiki. This script allows for quick and accurate computations by adjusting the relevant variables.

## Comparison with Original Paper Results

The results produced by the MATLAB live script are compared with those from the original paper. Despite the absence of certain bandwidths in the release, the script’s output matches the original results for 50, 80, and 100 MHz bandwidths, for both single cell and single user throughput rates.

![image](https://github.com/EngrIbrahimAdnan/5G_network_optimization_suite/assets/123921774/e94ecee0-96a3-40f8-8ca0-4d176b3516f1)


## Conclusion

This wiki has provided a comprehensive analysis of fundamental 5G calculations necessary for estimating data rates and the number of required base stations in a given cluster area. By breaking down the calculations into smaller, manageable tasks, the approach facilitates a better understanding for users, particularly beginners. This methodological framework aims to enhance the efficiency and effectiveness of 5G network optimization efforts.

**Acknowledgments**

The insights and calculations presented in this wiki are based on both the original paper and additional analyses conducted using MATLAB. Special thanks to my colleagues and mentors who provided valuable feedback and support throughout this project.

**References**

1. https://doi.org/10.54327/set2021/v1.i2.15
2. https://www.iselect.com.au/internet/5g-australia/5g-vs-4g/
3. https://rantcell.com/comparison-of-2g-3g-4g-5g.html