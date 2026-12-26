# 3D Brain Tractography & Biophysical Neural Simulation

An interactive 3D brain that you can explore in the browser. Fibres inside a glass-like brain light up as signals travel along them, and the signals come from a working neural network model, not a canned animation.

**[▶ Open the live demo](https://pangya12345.github.io/3D-Brain-Tractography-Biophysical-Neural-Simulation/)**: works on computers, phones and tablets, with no install or login.

![The glass brain with glowing fibre tracts and the control bar](docs/screenshot.png)

## What you can do

- **Look around:** drag to rotate, scroll or pinch to zoom.
- **Find the parts:** point at the brain (or tap it on a phone) to see each lobe's name, what it does, and how many neurons it holds.
- **Send a signal:** click anywhere on the brain, or press **Send a signal**, and watch gold pulses spread along the fibres.
- **Change the brain state:** slide between four states, or tap one:

  | State | Rhythm | What it shows |
  |---|---|---|
  | Calm | alpha, about 10 Hz | relaxed rest |
  | Normal | beta, about 20 Hz | awake and alert |
  | Focus | gamma, about 40 Hz | hard thinking |
  | Overload | runaway | the brain's brakes fail and activity spreads, like a seizure |

- **Experiment:** **Settings** has sliders for the numbers in the model, each with a plain explanation of what sliding left and right does.
- **See the science:** **How it works** shows the three formulas with live numbers, a glossary of terms, neuron counts per region and a spike raster plot.

Keyboard shortcuts: `1`–`4` pick a brain state, `S` sends a signal, `Space` pauses.

## The science behind it

The brain contains **610 neuron groups** (487 excitatory, 123 inhibitory) joined by about **2,400 fibres**. Three pieces of physics drive everything you see.

### 1. Leaky integrate-and-fire (LIF) neurons

```
τm · dV/dt = −(V − V_rest) + R · I_syn + I_noise
```

Each neuron gathers charge from incoming signals and slowly leaks back to rest. When its voltage reaches the threshold it fires a spike, resets, and rests briefly.

| Constant | Value |
|---|---|
| Resting potential V_rest | −70 mV |
| Threshold V_th | −55 mV |
| Reset potential V_reset | −75 mV |
| Refractory period | 2 ms |
| Time step | 0.1 ms (Euler method) |

Excitatory neurons push the next neuron towards firing; inhibitory neurons push it away. The **inhibition strength** (g) sets the balance between the two.

### 2. Cable theory and conduction

```
delay = L ÷ v        strength = e^(−L/λ)
```

A spike needs time to cross a fibre of length L at conduction velocity v, so every connection has a real physical delay. Thicker, myelinated fibres conduct faster and lose less signal on the way.

### 3. Hebbian plasticity

```
dw/dt = η · x_pre · x_post − (w − w₀) ÷ τw
```

"Neurons that fire together wire together." When one neuron helps another to fire, the connection between them grows stronger. Unused connections slowly drift back to normal.

### Brain rhythms

The rhythms are not drawn on: they emerge from the network. A thalamic pacemaker sets the beat, and excitatory and inhibitory neurons push and pull against each other. Measured in the model, the activity peaks near 10 Hz (Calm), 20 Hz (Normal) and 40 Hz (Focus).

### Simplifications

- Each dot stands for a **group** of neurons, not a single cell. A real human brain has about 86 billion neurons.
- Time is **slowed down** so signals are visible: real conduction delays are only a few milliseconds. The **Time scale** slider controls this, and all numbers on screen are in real model milliseconds.
- The brain shape and fibre paths are generated procedurally to look anatomical; they are not taken from a real scan.

## Run it locally

The whole app is one file, `index.html`. Download it and open it in a browser. An internet connection is needed the first time, to load [Three.js](https://threejs.org/) r128 from a CDN.

## Built with

- [Three.js](https://threejs.org/) r128: 3D rendering, OrbitControls and bloom
- Custom GLSL shaders for the glass cortex (Fresnel rim lighting, folds and lobe outlines)
- Plain JavaScript for the simulation engine, with no build step

## Learn more

- *Neuronal Dynamics*, W. Gerstner et al.: LIF neurons, synapses, plasticity and networks ([free online](https://neuronaldynamics.epfl.ch/))
- *Theoretical Neuroscience*, P. Dayan and L. F. Abbott
- [Neuromatch Academy](https://neuromatch.io/): computational neuroscience course with hands-on Python tutorials
