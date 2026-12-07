# DIMM to RINGSS Upgrade

```{abstract}
In an era with ever-growing telescopes and cameras, reliable atmosphere monitors are necessary as ever. From earlier DIMM and MASS, these monitors have been constantly evolving, with different challenges and caveats in their construction and design. In the last decade, Andrei Tokovinin and collaborators introduced the Ring Image Next Generation Scintillation Sensor (RINGSS) as a new solution for turbulence profiling and atmosphere characterization. Here we present the development, simulation, understanding of a new iteration of RINGSS and show the simulation reproduces the on-sky RINGSS seeings closely (R ≈ 0.99), supporting the feasibility of the 304 mm design. This technote follows the progress and preliminar results of a successful RINGSS port and simulation, along with expected follow-up work.
```

## 1. Overview and Objective

RINGSS combines a scintillation sensor and a motion monitor, as originally designed by Tokovinin, in a compact 127mm off-the-shelf telescope, in combination with a set of lenses and a camera capable of over one-thousand frames per second in a small region of interest[[3]](#bibliography), all this to maintain a quick processing time and low-cost equipment.[[5]](#bibliography) We then take this idea and tackle it with a question, "Can we develop a bigger diameter RINGSS?". 

We aim to upgrade an under-used DIMM telescope at Rubin (commonly refered to as Portable DIMM or DIMM:2) with three objectives in mind; the current Tower DIMM has a bias issue under certain weather conditions like low wind speed, as RINGSS will be more sensible to ground layer turbulence might be able to discern and reduce that bias, on another hand, as we said a larger RINGSS is more sensible to the ground layer due to more diffraction and higher Signal to Noise Ratio, so it picks up smaller atmosphere speckles and this size larger than 150mm was said by Tokovinin to be feasible but he didn't test it,[[3]](#bibliography) henceforth the investigative nature of this project. 

*Jira Ticket: [RSO-163](https://rubinobs.atlassian.net/issues/?jql=parent%20%3D%20%22RSO-163%22%20ORDER%20BY%20created%20ASC)*

## 2. Theory

The straight-forward objective of these sky monitors is to measure and characterize how the atmosphere affects the image quality we can achieve with our telescopes.[[7]](#bibliography) From the perspective of our telescopes, the effect on the wavefront is the sum of every atmospheric layer collapsed into a single distorted screen at the pupil. RINGSS takes series of images arranged in a datacube of a defocused bright single star and measures the Optical Turbulence Profile along it's optical path [[4]](#bibliography) in order to discretize the different layers of the atmosphere, the ground layer, close to us within 1 kilometer [[9]](#bibliography), and the free atmosphere, above the ground layer up to 16 kilometers in our measurements.

In other words, RINGSS works by measuring a defocused pupil image of the telescope's main mirror. It is essentially an evolution of the earlier MASS-DIMM instrument, which combined the MASS and DIMM channels through a complex arrangement of lenses and mirrors. RINGSS instead introduces spherical aberration with (one or two) lenses[[4]](#bibliography) to form a sharp conic wavefront focused in the radial direction, hence the "Ring" in the name.[[4]](#bibliography) That single ring carries both signals at once: the brightness variations around the ring act as a scintillation sensor (the MASS analogue), recovering the turbulence contributed by each atmospheric layer, while the deformation of the ring, measured by dividing it into eight opposed sectors, gives a DIMM-like sector seeing[[1]](#bibliography). For this to work the ring must be narrow enough to keep good contrast, which is exactly what the introduced aberrations achieve.[[9]](#bibliography)

We take into account the Kolmogorov power law, Fried parameter, Rytov variances, Weights of each layer, Turbulence Profile and then derive wind speed, free atmosphere, sector seeing and scintilaltion seeing. In that order, they work as follows: 
- **The Kolmogorov power law:** ($r^{-11/6}$ in the spatial-frequency domain) sets the statistics of the phase screen.
- **The Fried parameter:** the single scalar that encodes the seeing for a given *turbulence integral J* (via $J = 0.423\,(2\pi/\lambda)^2\,r_0^{-5/3}$, with $\mathrm{seeing} \propto J^{0.6}$).
- **The Rytov variance:** ($\sigma_R^2 = 19.22\,\lambda^{-7/6}\sum_i z_i^{5/6}\,J_i$) it predicts how much scintillation a layer at a given height should produce and is used as a physical sanity check on the simulated screen.
- **The per-layer weights:** ($W_m(z) \propto \sin^2(\pi\lambda z f^2)$) pre-computed response functions that say how strongly each layer contribute to each measured angular mode: low modes map to high layers, high modes to the ground (z ∝ 1/m²).

Then, if we take the weights and we invert them against the measured power spectrum (a non-negative least-squares fit) we get in return the turbulence profile J(h) (h being the layer/altitude). From that profile we find the total (scintillation) seeing (`see`, `fwhmScintillation`) by collapsing every layer, the free-atmosphere seeing (`fsee`, `fwhmFree`) by integrating only layers above an arbitrarily selected kilometer, and the sector seeing (`see2`, `fwhmSector`) from the radius-motion variance. Wind speed (wind) comes from how fast the scintillation pattern changes between consecutive frames. From the Fried Parameter r0 and the wind we then get the coherence time (`tau`) τ0 $(\tau_0 = 0.31\,r_0/\bar{v})$, and from the profile's effective height the isoplanatic angle (theta) θ0 $(\theta_0 = 0.31\,r_0/\bar{h})$.

## 3. Simulations and models

### Zemax
Out from manufacturer-sourced schemas and simple measurements of the telescope, we were able to broadly design the optical model in Ansys' Zemax Optical Modelling software, where it let us test for different combination of lenses and cameras, thanks to lens models provided by ThorLabs or Edmund Optics. This model was later reinforced by the optical characterization of the telescope through Xin and Claver's Curvature WaveFront Sensing (CWFS) scripts[[8]](#bibliography), as we found the native aberrations of the OTA without needing to disassemble it (and produce more aberrations). The images taken for the CWFS software should be taken at night and with point-source stars, but at the moment of this testing there was the on-going August 2026 storms, so we didn't have the mount at our disposition. We improvised these point-sources with streetlight lamps at 2km and 10km, taking into account the distance and size of each, they performed as point-sources for the telescope configuration, which used a 7.4 µm pixel Prosilica GC650 camera at the time. 

The resulting native aberrations for the telescope are $Z4=-2.27e^{-3}$ wave units, and $Z11=-1.4e^{-3}$ waves, which are expected from a well collimated telescope. From these we tested the optical assembly using Lens files from Thorlabs until we achieved a configuration that satisfied us, which resulted in aberrations of $Z4=-6.811$ and $Z11=0.622$ waves (in particular with 125mm focal length lens), close to the $Z11=-0.1 \cdot Z4$ stablished by Andrei [[4]](#bibliography), as these are affected by the distance between mirror, lens and camera, they can be fine adjusted through focusing or changing lenses once we test on-sky.

![Isometric view](./images/Isometric.jpg)

### Python
Andrei Tokovinin developed a numerical simulation to test possible configurations and check the modelling was correct for on-sky observations.[[6]](#bibliography) Even though this was scripted in IDL, we translated the codes to Python 3.8 as close as possible, maintaining procedures, and adapting it to the different methods Python has, as well as making it more human readable and easy to test, both in Command Line Interface (CLI) and in a Jupyter Notebook.

The RINGSS code can be split into three sections: Acquisition, Profile Restoration and Simulation. Currently we take into account Simulation and Profile Restoration, as we can feed adapted values and conditions corresponding to our new RINGSS iteration into the simulation and the Profile Restoration works independently of where the data cube comes from, but we reference the input values to compare with the outputs. Simply, the simulation proceeds as follows:

1. `simatm.py` builds the atmosphere. It computes the Fried parameter `r0` and the turbulence integral from user input values, splits them into a low and a high layer. For each layer generates a Kolmogorov phase screen ($r^{-11/6}$ spectrum scaled by $0.023^{1/2}$) via a Fast Fourier Transform. Then propagates the complex field layer-to-layer (starting at 16km, 8km, 4km and so on) and down to the ground with an angular-spectrum (Fresnel) step. The resulting output screen carries both the phase distortion and the height-dependent scintillation discussed in the Theory section. The field is saved to `atm.npz`, an image of it into the images folder, and as a diagnostic it prints the measured scintillation against the theoretical Rytov variance.
2. `ringsim.py` turns the simulated atmosperic screen into what the camera would see. It loads `atm.npz`, applies the telescope's annular pupil and the defocus/spherical wavefront (Zernike's coefficients 4 and 11) to form the ring's conic wavefront. Then it slides the pupil across the screen frame by frame at the inputted wind speed, forming a time-resolved cube of ring images with photon (Poisson) and read-out (Gaussian) noise added. The data cube produced is then written as a FITS file, standing in for a real camera acquisition image cube.
3. `cubecoef.py` reduces the cube the same way that on-sky would: it analyzes a circular mask to find the ring, and centers every frame (sub-pixel Fourier shift) based on the intensity variation. Then each frame is projected onto a set of sector and cos/sin angular masks to extract per-frame coefficients.
4. `statmom.py` turns each frame coefficients into statistics. It finds the variance and one-frame-lag covariance (statistical moments) of each angular mode (the power spectrum) and the differential radius variance of opposite sectors (the DIMM-like signal).
5. `weights.py` computes the altitude response functions (how strongly a layer at each height contributes to each measured mode) for two reference star colours, by the same Fresnel-propagation method used in simatm but run analytically per layer. As these weights depend only on the hardware, they are calculated once and stored so they can be retrieved faster.
6. `profrest.py` does the inversion and profile restoration. It noise-subtracts and corrects saturation in the measured power, fits it against the weights with a non-negative least-squares (`nnls`) solver to recover the turbulence profile `J(h)`, and from that profile reads out the scintillation (total), free-atmosphere and sector seeings, the wind speed, coherence time and isoplanatic angle.
7. `testsimul.py` is the main script that calls all previous stages in sequence. It computes and stores the final measurements in a `.csv` file to analyze later, along with the inputs and outputs. This script was incorporated to `autorunsimul.py`, which inputs values hard-coded and runs several times the script.

## 4. Hardware and implementation

As the current Tower DIMM at Rubin, we are using an IOptron Ritchey-Chretien 12" OTA, in conjuntion with a 25.4 mm Ø and 125 mm Focal length ThorLabs lens at a distance of 152.9 mm from the backplate and at 59.44 mm to the camera, that as we said earlier is currently a new Allied Vision Mako G-040B Monochrome camera, with a CMOS detector of 728 x 544 pixels with 6.9 microns in size, but to achieve the 1000 FPS needed we only use a 64x64 ROI. This camera should be characterized to find the Read Out Noise and Spectral Response, and infront of it there will be installed two filters that constrain the incoming light from the telescope to only 400nm to 700nm (FESH0700 + FELH0550 ThorLabs filters). The mount wasn't upgraded, as the Astelco NTM-600 is still a working piece, allowing the telescope to easily follow the stars in equatorial mode, reducing vibrations and movements from the mount that would be introduced to the camera, therefore to the acquisition and processing program. 

This configuration will be dry-tested on sky, with pending acquisition software and fully deployed on 2027.

![3DLayout lens}(./images/3DLayout2.jpg)

## 5. Testing

We tested the Python port against real on-sky samples, feeding the Pachon RINGSS `sector` seeing as the simulation input and comparing each recovered channel against its matched Pachon measurement (1355 matched samples, 0.45–3.5"). With the caveat that no two monitors calibrate exactly against each other due to inherent biases, we look for the trend each channel follows:

- **Sector seeing** (`see2`, `fwhmSector`) tracks its input almost 1:1 (R ≈ 0.99), mean ratio 0.99 against the Pachon sector seeing (R ≈ 0.93 against the co-located DIMM). This robust DIMM-like channel recovers the input faithfully.
- **Scintillation seeing** (`see`, `fwhmScintillation`) sits ~20% below the sector *input* (ratio ≈ 0.79), but this is the expected physical gap between the scintillation and sector channels, not a simulation error as against the Pachon scintillation seeing, the correct like-for-like comparison, it matches almost exactly (R ≈ 0.99, ratio ≈ 1.01). The simulation reproduces the real scintillation channel.
- **Free-atmosphere seeing** (`fsee`, `fwhmFree`) correlates with the Pachon free-atmosphere seeing (R ≈ 0.83) but runs ~20% high (ratio ≈ 1.20), and is the noisiest of the three.
- **Wind speed** (`wind`, `wind`) is effectively decoupled from the real wind (R ≈ 0.14, sitting ~14 m/s regardless of input), consistent with Andrei Tokovinin's note that, with a single uniformly-translated phase screen (a frozen flow), the recovered wind is not a meaningful quantity in these simulations.

In short, the sector and scintillation seeings reproduce their matched on-sky channels to within a few percent, the free-atmosphere channel is biased ~20% high, and the wind is independent due to modelling.

## 6. Discussion

We find that the characterized optical model allows the larger configuration, and is backed by the Python port of Tokovinin's IDL simulation. The sim's and reduction scripts were verified against the original, and run end-to-end with our telescope, recovering turbulence profiles and allowing us to isolate differences. Validated against matched on-sky Pachon data, the sector and scintillation seeings reproduce their respective channels to within a few percent (R ≈ 0.99), while the free-atmosphere channel runs ~20% high. That gap between the scintillation and sector seeings is the expected physical difference between the two channels, with secondary contributions from known restoration choices (the mmax cut, the NNLS noise handling, and the weighting-grid resolution) that are catalogued for follow-up. The recovered wind is not physically meaningful in these single-screen, frozen-flow simulations, as expected. Taken together, these results give us enough confidence in the optical and numerical model to proceed with the hardware assembly, planned for 2027.\
We leave the Zemax model, Simulation Port, original scripts and reference files in this technote's repository for further investigations and proceedments.

## 7. Pending work

As our time was limited and the IDL ports required a lot of learning and troubleshooting, we still have some tasks to do or delegate in the future. The camera still has to be characterized, for which we have a white LED board to allow us a flat white image, as the RON and the gain of the camera affect the processing, and we need this camera both for RINGSS and to upgrade the Tower DIMM. To prepare for a full deployment we also need to adjust the acquisition software, as the already existing scripts, like those by Dobbyn[[9]](#bibliography), are fit for the smaller RINGSS and its camera, and it'll be useful for a possible full-on campaign in all Cerro Pachón. Finally it would be useful if we contrasted this data with satellite and atmospheric data to have another point of view in the turbulence profile.

(bibliography)=
## 8. Bibliography

1. [From Differential Image Motion to Seeing](https://github.com/lsst-so/sotn-009/blob/main/archive/From%20Differential%20Image%20Motion%20to%20Seeing.pdf)
2. [Model of optical turbulence profile at Cerro Pachón](https://github.com/lsst-so/sotn-009/blob/main/archive/Model%20of%20optical%20turbulence%20profile%20at%20Cerro%20Pachon.pdf)
3. [RINGSS turbulence sensor based on Celestron Nexstar 5SE](https://github.com/lsst-so/sotn-009/blob/main/archive/RINGSS%20turbulence%20sensor%20based%20on%20Celestron%20Nexstar%205SE.pdf)
4. [Measurement of turbulence profile from defocused ring images](https://github.com/lsst-so/sotn-009/blob/main/archive/Measurement%20of%20turbulence%20profile%20from%20defocused%20ring%20images.pdf)
5. [Site monitor based on the RINGSS concept](https://github.com/lsst-so/sotn-009/blob/main/archive/Site%20monitor%20based%20on%20the%20RINGSS%20concept.pdf)
6. [Python software for turbulence measurements with RINGSS](https://github.com/lsst-so/sotn-009/blob/main/archive/Python%20software%20for%20turbulence%20measurements%20with%20RINGSS.pdf)
7. [The elusive nature of seeing](https://github.com/lsst-so/sotn-009/blob/main/archive/The%20elusive%20nature%20of%20seeing.pdf)
8. [CWFS Github repository](https://github.com/bxin/cwfs)
9. [An Embodiment of the Ring-Image Next Generation Scintillation Sensor](https://github.com/lsst-so/sotn-009/blob/main/archive/An%20Embodiment%20of%20the%20Ring-Image%20Next%20Generation%20Scintillation%20Sensor.pdf)
