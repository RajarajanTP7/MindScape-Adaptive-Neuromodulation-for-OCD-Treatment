# MindScape: Adaptive Neuromodulation for OCD Treatment

> 🏆 **2nd Place Winner** - BE772 Neurotechnology Devices Course Project Presentation

**Shaping conscious experience through precise, adaptive neuromodulation**

[![License](https://img.shields.io/badge/License-Research-blue.svg)](LICENSE)
[![Stage](https://img.shields.io/badge/Stage-Prototype%20Concept-orange.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Neurotechnology-purple.svg)]()

---

## 📋 Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [Our Solution](#our-solution)
- [Scientific Rationale](#scientific-rationale)
- [System Architecture](#system-architecture)
- [Technical Specifications](#technical-specifications)
- [Implementation Strategy](#implementation-strategy)
- [Clinical Workflow](#clinical-workflow)
- [Market Analysis](#market-analysis)
- [Regulatory Pathway](#regulatory-pathway)
- [Development Roadmap](#development-roadmap)
- [Future Applications](#future-applications)
- [Cost Analysis](#cost-analysis)
- [Team](#team)
- [References](#references)

---

## 🎯 Overview

**MindScape** is an integrated neurotechnology platform that combines Virtual Reality (VR) exposure therapy, intermittent Theta Burst Stimulation (iTBS), and functional Near-Infrared Spectroscopy (fNIRS) monitoring to provide comprehensive, adaptive treatment for Obsessive-Compulsive Disorder (OCD).

Unlike traditional fragmented treatment approaches that require multiple providers and lengthy timelines, MindScape delivers a unified therapeutic workflow that:
- Precisely controls exposure scenarios through VR
- Enhances neural plasticity through targeted iTBS stimulation
- Monitors real-time brain activity with fNIRS
- Adapts treatment based on physiological feedback

### Key Innovation

MindScape is the **first-of-its-kind integrated system** that synchronizes exposure therapy, brain stimulation, and neuroimaging in a single device, addressing the critical limitation that TMS is most effective when delivered immediately after symptom provocation—a timing impossible to achieve with current separated treatment modalities.

---

## 🔍 The Problem

### Obsessive-Compulsive Disorder (OCD)

- **Prevalence**: Affects 1.2-2.3% of US adults (~5 million people)
- **Pathophysiology**: Dysfunction in the Cortico-Striatal Thalamo-Cortical (CSTC) loop
- **Key Brain Regions**: Frontal cortex, subcortical structures, Supplementary Motor Area (SMA), dorsomedial prefrontal cortex (dmPFC), dorsolateral prefrontal cortex (dlPFC)

### Limitations of Current Standard of Care

| Challenge | Impact |
|-----------|--------|
| **Fragmented Care** | Multiple providers, separate treatment modalities |
| **High Non-Response Rates** | 40-60% don't fully respond to medication and therapy alone |
| **Long Treatment Timelines** | Weekly ERP sessions for months + daily TMS for 4-6 weeks |
| **Limited ERP Control** | Cannot precisely model fear-provoking scenarios in vivo |
| **Timing Disconnect** | TMS most effective after symptom provocation, but impractical outside clinical settings |
| **No Biomarkers** | Trial-and-error approach without physiological feedback |
| **Slow Onset** | Meaningful improvement takes months |

### Current Treatment Landscape

**Exposure and Response Prevention (ERP)**
- Weekly 60-minute sessions for months (or intensive daily sessions)
- Requires gradual increase in trigger intensity
- Limited by what situations can be created in real-world settings
- Inability to finely control trigger intensity

**Transcranial Magnetic Stimulation (TMS)**
- 25-45 minute sessions, 5 times per week for 4-6 weeks
- Most effective when delivered after exposure to triggers
- Impractical to coordinate with ERP if exposure occurs outside clinical setting

**Medications (SSRIs/SRIs)**
- Slow onset of action
- Significant side effects
- 40-60% treatment resistance

---

## 💡 Our Solution

### Unified Treatment Platform

MindScape consolidates three treatment modalities into a single integrated workflow:

| Traditional Approach | MindScape Approach |
|---------------------|-------------------|
| Multiple treatment pathways requiring multiple providers | One device delivering integrated care |
| Frequent appointments increasing patient burden | Streamlined treatment sessions (30-40 minutes) |
| Limited ERP scenario control | VR-based precise, graded exposure scenarios |
| No real-time physiological feedback | fNIRS monitoring of brain activity during treatment |
| TMS delivered separately from exposure | iTBS synchronized with VR-induced symptom provocation |

### Core Capabilities

1. **VR Exposure Therapy**
   - Precise control of any exposure scenario
   - Gradual and customizable fear intensity scaling
   - Repeatable, standardized triggers
   - Immediate symptom provocation

2. **iTBS Neuromodulation**
   - Delivered during high cognitive load windows
   - Targets SMA, dmPFC, and dlPFC
   - 3-5 minute efficient protocols
   - LTP-like plasticity induction

3. **fNIRS Neuroimaging**
   - Real-time hemodynamic monitoring
   - 24-32 channels covering key OCD regions
   - Pre/during/post-stimulation recording
   - Objective assessment of treatment response

---

## 🧬 Scientific Rationale

### Evidence Base

#### iTBS for OCD
- **Mechanism**: iTBS (especially with symptom provocation) yields significant reductions in Yale-Brown Obsessive-Compulsive Scale (Y-BOCS) scores in treatment-resistant OCD
- **Efficiency**: Induces LTP-like plasticity in 3-5 minutes vs. 20-40+ minutes for standard rTMS
- **Plasticity**: Delivers 50 Hz bursts at theta rhythm (5 Hz), mimicking natural long-term potentiation patterns

#### VR Exposure Therapy
- Strong evidence in anxiety disorders, PTSD, and increasingly in OCD
- Allows graded, repeatable exposure scenarios impossible or impractical in real life
- Proven effectiveness in phobias, mental disorders (anxiety, schizophrenia, autism), and substance abuse
- FDA approval precedent: RelieVRx for chronic lower back pain

#### fNIRS Integration
- **Targeting**: Maps individual brain activity patterns to identify optimal stimulation sites
- **Monitoring**: Real-time cortical physiology feedback during treatment
- **TMS Compatibility**: Optical signals unaffected by strong magnetic fields (no artifacts)
- **Depth Resolution**: Matches TMS focal area (~2-3 cm)
- **Positioning Flexibility**: Not constrained by MRI scanner pragmatics

### Neural Targets

**Primary Target: Supplementary Motor Area (SMA)**
- Involved in response inhibition, habit formation, compulsive motor patterns
- Validated TMS target for reducing compulsions
- EEG reference: FCz (midline), extending ±2-3 cm along sagittal plane

**Secondary Target: Dorsomedial Prefrontal Cortex (dmPFC)**
- Critical node in CSTC circuit dysfunction
- EEG reference: Fz / AFz (midline frontal)

**Tertiary Target: Dorsolateral Prefrontal Cortex (dlPFC)**
- Executive function and cognitive control
- EEG reference: F3 (left), F4 (right)

---

## 🏗️ System Architecture

### Hardware Components

#### 1. Two-Layer Headframe Design

**Layer 1: fNIRS Foundation**
- Skin-contact layer with full optode grid
- 24-32 channels (covering L/R dlPFC, dmPFC, SMA)
- Short-separation channels for scalp signal regression
- Sampling: 90-120 Hz, <20 ms latency
- Wavelengths: 760/850 nm continuous-wave

**Layer 2: Modular TMS Mounting**
- Three coil mounting ports (SMA, dmPFC, dlPFC)
- Figure-8 70mm coil (primary)
- Optional angled figure-8 for dmPFC
- Snap-fit, modular design for quick positioning
- Keyed, locking high-voltage connectors

#### 2. iTBS/TMS Stimulator
- Standard iTBS protocol: 3-pulse 50 Hz bursts @ 5 Hz
- Intensity range: 0-120% Active Motor Threshold (AMT)
- Temperature sensors with air cooling (quiet fans)
- FPGA-based precision timing system

#### 3. VR Head-Mounted Display
- Weight: <600g
- Refresh rate: 90-120 Hz
- Latency: <20 ms
- Compatible with modular headframe

#### 4. Physiological Sensors
- Heart rate chest strap
- Galvanic skin response (GSR) finger sensor
- Temperature sensor
- All integrated for comprehensive stress response monitoring

### Software Architecture

**Data Acquisition Pipeline**
```
┌─────────────┐
│   fNIRS     │ → 200 KB/s (raw + overhead)
├─────────────┤
│ Physio (HR, │ → 50 KB/s
│ GSR, Temp)  │
├─────────────┤
│ VR Telemetry│ → 100 KB/s (+ event logs)
├─────────────┤
│ iTBS Logs   │ → 10 KB/s (pulse telemetry)
└─────────────┘
   Total: ~360 KB/s (raw ingest)
   
Storage: ~1.4 GB/hour per session
100 sessions → 200 GB
Local storage plan: 2 TB for pilot buffering
```

**Processing Components**
- Artifact suppression pipeline (fNIRS/TMS interference removal)
- Real-time hemodynamic signal processing
- VR scenario engine with physiological triggers
- Adaptive iTBS timing controller
- Session analytics and progress tracking

---

## ⚙️ Technical Specifications

### fNIRS Channel Placement

| Target | EEG Reference | Source Layout | Detector Layout | Coil Position |
|--------|---------------|---------------|-----------------|---------------|
| **SMA** | FCz, ±2-3cm sagittal | 4-6 sources FCz→Cz | 6-8 detectors, 3cm separation | 1-2cm posterior to FCz |
| **dmPFC** | Fz/AFz midline | 4 sources Fz→AFz | 4-6 detectors, 3cm separation | 2-3cm anterior to Fz |
| **dlPFC** | F3 (L), F4 (R) | 4 sources per hemisphere | 4-6 detectors/hemisphere | 5cm rule or BeamF3 |

### iTBS Protocol Parameters

```
Protocol: Intermittent Theta Burst Stimulation
├─ Burst Pattern: 3 pulses @ 50 Hz
├─ Burst Frequency: 5 Hz (theta rhythm)
├─ Session Duration: 3-5 minutes
├─ Intensity: 80% AMT (adjustable 0-120%)
├─ Timing: Delivered during VR-induced high cognitive load
└─ Total Pulses: ~600 per session
```

### VR Exposure Session Structure

**Total Duration**: 30-40 minutes (including setup)  
**VR Exposure Block**: 15-20 minutes with interleaved iTBS

```
Session Flow:
┌──────────────────────────┐
│ 1. Calibration (5 min)   │
│    - AMT determination   │
│    - fNIRS signal check  │
│    - VR comfort adjust   │
├──────────────────────────┤
│ 2. Baseline (2-3 min)    │
│    - Neutral VR scene    │
│    - Physio baseline     │
├──────────────────────────┤
│ 3. Graded Exposure       │
│    - Low trigger (5 min) │
│    - iTBS burst #1       │
│    - Med trigger (5 min) │
│    - iTBS burst #2       │
│    - High trigger (5 min)│
│    - iTBS burst #3       │
├──────────────────────────┤
│ 4. Cool-down (3-5 min)   │
│    - Return to neutral   │
│    - Recovery monitoring │
└──────────────────────────┘
```

### VR Exposure Storyboard Examples

**Contamination OCD**
- Scene 1: Clean environment (baseline)
- Scene 2: Slightly dirty surface
- Scene 3: Public restroom door handle
- Scene 4: Garbage bin interaction
- Scene 5: Hospital environment

**Checking OCD**
- Scene 1: Empty room (baseline)
- Scene 2: Unlocked door visible
- Scene 3: Stove with ambiguous "off" state
- Scene 4: Home exit with uncertainty
- Scene 5: High-stakes departure scenario

**Symmetry/Ordering OCD**
- Scene 1: Organized space (baseline)
- Scene 2: Slightly misaligned objects
- Scene 3: Books out of order
- Scene 4: Furniture asymmetrically arranged
- Scene 5: Complete environmental disorder

---

## 📊 Implementation Strategy

### Staged Rollout (4-Phase Approach)

#### Stage 1: Single-Target System (Months 0-12)
**Focus**: Fastest path to IRB approval and clinical validation
- SMA-only stimulation
- Basic VR exposure scenarios
- fNIRS monitoring (passive, not closed-loop)
- Fixed iTBS protocols
- **Goal**: Establish safety and preliminary efficacy

#### Stage 2: Multi-Target Expansion (Months 12-18)
**Focus**: Enhanced therapeutic coverage
- Add dmPFC and dlPFC coil mounting slots
- Multi-region stimulation protocols
- Expanded VR scenario library
- **Goal**: Optimize target selection per patient subtype

#### Stage 3: Closed-Loop Activation (Months 18-24)
**Focus**: Adaptive treatment based on biomarkers
- Real-time fNIRS-triggered iTBS
- Physiological threshold-based stimulation
- Dynamic VR intensity scaling
- **Goal**: Personalized, responsive therapy

#### Stage 4: Full Adaptive Platform (Months 24+)
**Focus**: Complete personalization and expansion
- Machine learning prediction models
- Multi-condition treatment protocols (PTSD, MDD, Bipolar)
- Home-based treatment options (future consideration)
- **Goal**: Market-leading adaptive neurotechnology platform

---

## 🏥 Clinical Workflow

### Pre-Treatment Assessment
1. Standard clinical OCD evaluation (Y-BOCS, symptom subtyping)
2. AMT determination for iTBS calibration
3. VR comfort and motion sickness screening
4. Baseline fNIRS mapping of CSTC circuit activity
5. Custom VR scenario selection based on patient triggers

### Treatment Session Protocol
1. **Setup (5 min)**: Headframe fitting, sensor placement, VR calibration
2. **Baseline Recording (2-3 min)**: Neutral VR environment, physiological baseline
3. **Graded Exposure + iTBS (15-20 min)**: 
   - Progressive VR trigger intensity
   - iTBS delivered at peak cognitive load
   - Continuous fNIRS and physio monitoring
4. **Recovery (3-5 min)**: Return to neutral, post-treatment assessment
5. **Documentation**: Session data stored, progress reviewed

### Treatment Schedule
- **Frequency**: 3-5 sessions per week
- **Duration**: 4-6 weeks for initial course
- **Taper**: Reduced frequency in final 2 weeks
- **Total Sessions**: 12-25 (vs. traditional ERP: 12-16 weeks + separate TMS: 20-30 sessions)

### Outcome Measures
- **Primary**: Y-BOCS score reduction
- **Secondary**: Session-by-session fNIRS response patterns
- **Tertiary**: Patient-reported anxiety during exposures, treatment compliance, quality of life

---

## 📈 Market Analysis

### Market Size

| Metric | Value | Source |
|--------|-------|--------|
| **US OCD Prevalence** | ~5 million adults | NIMH |
| **Treatment-Resistant** | ~2.5 million (40-60% non-responders) | Clinical studies |
| **Current US Market** | $600 million USD | DelveInsight 2024 |
| **Target Addressable Market** | Treatment-resistant patients in specialized clinics | - |

### Market Entry Strategy

#### Phase 1: Academic Medical Centers (Years 1-2)
**Target**: 20-30 large university hospitals and research centers

**Approach**:
- Initially **without fNIRS** to reduce regulatory complexity
- Focus on generating clinical evidence
- Validate VR + iTBS integration effectiveness
- Establish thought leader partnerships

**Pricing**: $35k-$120k per unit (prototype phase)

#### Phase 2: fNIRS Integration (Years 2-3)
**Target**: Same academic partners + expansion

**Approach**:
- Roll out fNIRS monitoring as upgrade/add-on
- Position as research tool providing quantifiable biomarkers
- Regulatory pathway for enhanced system
- Generate comparative efficacy data

**Pricing**: $20k-$70k per unit (pilot scale economies)

#### Phase 3: Specialized Clinics (Years 3-5)
**Target**: 100+ smaller clinics specializing in OCD/anxiety

**Approach**:
- Proven clinical evidence from Phases 1-2
- Turnkey solution with training programs
- Subscription software model for VR content
- Focus on treatment efficiency (time/cost savings)

**Pricing**: $50k-$100k per unit (mass production)

#### Phase 4: Multi-Condition Expansion (Years 5+)
**Target**: General psychiatric clinics, broader mental health market

**Approach**:
- Expand to PTSD, Major Depressive Disorder, Bipolar Disorder
- Same hardware platform, different software packages
- Partnership opportunities with VR content developers
- Significantly larger addressable market

### Competitive Advantages

| Advantage | Impact |
|-----------|--------|
| **First-of-its-kind Integration** | No competitor offers single-workflow VR+TMS+fNIRS |
| **Timing Optimization** | Solves critical limitation of TMS-after-exposure |
| **Stronger Clinical Outcomes** | Synergistic effect of synchronized modalities |
| **High Client Retention** | Clinics become dependent on unique integrated workflow |
| **Recurring Revenue** | Subscription-based VR content and software updates |
| **Broad Applicability** | Platform approach enables multi-condition expansion |
| **Regulatory Efficiency** | TMS for OCD already FDA approved (510k pathway) |

---

## 🔬 Regulatory Pathway

### FDA Classification

**Device Class**: II - Moderate Risk  
**Regulatory Route**: 510(k) Premarket Notification

### Predicate Devices (TMS for OCD)

| Device | Manufacturer | FDA Status |
|--------|--------------|------------|
| **Brainsway Deep TMS System** | Brainsway | FDA Cleared for OCD |
| **NeuroStar Advanced Therapy** | Neuronetics | FDA Cleared for MDD, OCD |
| **Magstim Horizon 3.0** | Magstim | FDA Cleared |

### VR Therapy Precedents

| Product | Indication | Status |
|---------|------------|--------|
| **RelieVRx** | Chronic lower back pain | FDA Authorized |
| **RelateXR** | Addiction/substance abuse | Clinical Use |

### Regulatory Strategy

1. **Stage 1 Submission**: VR + iTBS without closed-loop fNIRS
   - Claim substantial equivalence to existing TMS systems
   - VR as enhanced exposure therapy (software feature)
   - Passive fNIRS monitoring (investigational)

2. **Stage 2/3 Submission**: fNIRS-triggered adaptive stimulation
   - Separate 510(k) or PMA supplement
   - Clinical evidence from Stage 1 deployment
   - Biomarker validation studies

### Clinical Trial Requirements
- **Pilot**: 20-30 patients at 2-3 academic centers (Stage 1)
- **Pivotal**: 100-150 patients multi-center randomized controlled trial
- **Endpoint**: Non-inferiority or superiority to standard TMS + ERP

---

## 🗓️ Development Roadmap

### Phase I: R&D and Prototype (18-24 months)

**Mechanical Engineering**
- [ ] Design two-layer headframe (fNIRS + TMS integration)
- [ ] Create modular coil mounting system
- [ ] Optimize optode placement for minimal hair interference
- [ ] Thermal management solution for iTBS generator

**Electronics and Control**
- [ ] FPGA-based precision timing system
- [ ] iTBS pulse generator with 0-120% AMT range
- [ ] fNIRS data acquisition system (24-32 channels)
- [ ] Multi-sensor integration (HR, GSR, temperature)

**Software Development**
- [ ] VR exposure scenario engine (Unity/Unreal)
- [ ] Real-time fNIRS processing pipeline
- [ ] Artifact suppression algorithms (TMS/motion artifacts)
- [ ] Session management and data logging
- [ ] Clinician interface for protocol customization

**Testing and Validation**
- [ ] Bench testing (phantom heads, signal quality)
- [ ] Safety testing (TMS safety standards, thermal limits)
- [ ] User experience testing (comfort, tolerability)
- [ ] Electromagnetic compatibility (EMC) testing

### Phase II: Clinical Validation (12-18 months)

**Pilot Study (n=20-30)**
- [ ] IRB approval at 2-3 academic medical centers
- [ ] SMA-only stimulation protocol
- [ ] Safety and tolerability assessment
- [ ] Preliminary efficacy signals (Y-BOCS reduction)
- [ ] fNIRS biomarker discovery (passive monitoring)

**Iterative Refinement**
- [ ] User feedback integration
- [ ] Protocol optimization based on pilot data
- [ ] Hardware reliability improvements
- [ ] VR scenario expansion based on patient responses

### Phase III: Regulatory and Market Prep (12-18 months)

**Regulatory Submission**
- [ ] 510(k) documentation preparation
- [ ] Predicate device comparison analysis
- [ ] Clinical data package compilation
- [ ] Quality management system (ISO 13485)
- [ ] FDA submission and review process

**Manufacturing Scale-Up**
- [ ] Transition from prototypes to pilot production
- [ ] Supplier qualification for optodes, coils, sensors
- [ ] Assembly line setup and training
- [ ] Quality control protocols

**Commercial Preparation**
- [ ] Marketing materials for academic medical centers
- [ ] Training programs for clinicians and technicians
- [ ] Customer support infrastructure
- [ ] Subscription software platform (VR content delivery)

### Phase IV: Launch and Expansion (Ongoing)

**Market Entry (Year 1-2)**
- [ ] 20-30 installations at academic medical centers
- [ ] Real-world evidence collection
- [ ] Key opinion leader (KOL) engagement
- [ ] Conference presentations and publications

**fNIRS Rollout (Year 2-3)**
- [ ] Closed-loop feature development
- [ ] Biomarker validation studies
- [ ] Regulatory submission for adaptive system
- [ ] Upgrade path for existing customers

**Broader Adoption (Year 3-5)**
- [ ] 100+ specialized OCD clinic installations
- [ ] Insurance reimbursement establishment
- [ ] International market expansion (CE mark, etc.)
- [ ] VR content library expansion

**Multi-Condition Expansion (Year 5+)**
- [ ] PTSD treatment protocols and clinical trials
- [ ] Major Depressive Disorder (MDD) software package
- [ ] Bipolar Disorder feasibility studies
- [ ] Strategic partnerships for content development

---

## 🌍 Future Applications

### Neuropsychiatric Conditions Sharing OCD Mechanisms

| Condition | Shared Pathophysiology | TMS Evidence | Market Size (US) |
|-----------|------------------------|--------------|------------------|
| **PTSD** | Cortico-striatal dysfunction, anterior cingulate hyperactivity | Promising results | ~8 million adults |
| **Major Depressive Disorder** | Glutamate/serotonin pathways, dlPFC hypoactivity | FDA approved | ~21 million adults |
| **Bipolar Disorder** | Prefrontal cortex dysfunction, mood regulation circuits | Emerging evidence | ~6 million adults |
| **Generalized Anxiety** | Amygdala-prefrontal connectivity | Under investigation | ~6.8 million adults |

### Platform Expansion Strategy

**Same Hardware → Different Software**
- Core headframe and iTBS system remain unchanged
- VR exposure scenarios customized per condition
- fNIRS targeting maps adapted to condition-specific circuits
- Regulatory pathway simplified (software-only changes)

**Partnership Opportunities**
- VR content developers for condition-specific scenarios
- Academic institutions for protocol development
- Insurance companies for value-based care models
- Digital therapeutics companies for integrated solutions

---

## 💰 Cost Analysis

### Development Costs (18-24 months)

| Category | Cost Range | Details |
|----------|------------|---------|
| **Mechanical Engineering** | $150k - $250k | Headframe design, modular slots, injection molds |
| **Electronics Development** | $200k - $300k | FPGA timing, iTBS control, fNIRS integration |
| **Software Engineering** | $250k - $400k | VR engine, artifact suppression, analytics |
| **Clinical Testing** | $100k - $150k | Pilot study expenses, IRB fees |
| **Total R&D** | **$700k - $1.1M** | Full prototype to pilot-ready system |

### Per-Unit Manufacturing Costs

| Production Stage | Cost per Unit | Key Drivers |
|------------------|---------------|-------------|
| **Prototype** (1-5 units) | $35k - $120k | Custom machining, hand assembly, low-volume components |
| **Pilot** (10-50 units) | $20k - $70k | Semi-automated assembly, negotiated component pricing |
| **Mass Production** (500+ units) | $50k - $100k | Injection-molded parts, bulk optode/coil orders, integrated PCBs |

### Component Breakdown (Pilot Scale)

| Component | Cost | Notes |
|-----------|------|-------|
| fNIRS System (24-32ch) | $8k - $25k | Largest variable; custom vs. COTS |
| iTBS Generator | $5k - $15k | FPGA, high-voltage drivers, cooling |
| Figure-8 Coils (3x) | $3k - $8k | Custom windings, temperature sensors |
| VR HMD | $1k - $3k | Commercial HMD (Meta Quest Pro, Varjo, etc.) |
| Headframe & Mechanics | $2k - $8k | CNC machining → injection molding transition |
| Sensors (HR, GSR, Temp) | $500 - $1.5k | Medical-grade physiological sensors |
| Enclosures & Cables | $500 - $2k | High-voltage shielding, connectors |
| Assembly & QC | $2k - $7k | Labor, testing, calibration |

### Revenue Model

**Hardware Sales**
- Academic medical centers: $70k - $120k per unit
- Specialized clinics (later stage): $50k - $80k per unit
- Target: 100 units in first 3 years → $5-10M revenue

**Subscription Software (Recurring)**
- VR content library + software updates: $500 - $1,500/month per device
- 100 active devices → $60k - $180k/year recurring revenue
- Higher margins (~70-80%) vs. hardware (~30-40%)

**Service Contracts**
- Maintenance, training, consultation: $5k - $15k/year per device
- Additional revenue stream for long-term customer relationships

---

## 👥 Team

**Project Team - BE772 Neurotechnology Devices**

- **Susie Pompi** - [Role/Specialization]
- **Will Sheehan** - [Role/Specialization]
- **Rodrigo Tuesta** - [Role/Specialization]
- **Rajarajan Thirunindrayur** - [Role/Specialization]

**Course**: BE772 - Neurotechnology Devices  
**Institution**: [University Name]  
**Award**: 🏆 2nd Place - Final Project Presentation

---

## 📚 References

### Clinical Evidence - OCD and TMS

1. Breiger, M., Baldi, S., Perlo, S., et al. (2025). Patterns, predictors, and effectiveness of TMS for treatment-resistant OCD: A Naturalistic study. *Transcranial Magnetic Stimulation*, 4, 100096.

2. Carmi, L., Alyagon, U., Barnea-Ygael, N., et al. (2018). Clinical and electrophysiological outcomes of deep TMS over the medial prefrontal and anterior cingulate cortices in OCD patients. *Brain Stimulation*, 11(1), 158–165.

3. Cocchi, L., Zalesky, A., Nott, Z., et al. (2018). Transcranial magnetic stimulation in obsessive-compulsive disorder: A focus on network mechanisms and state dependence. *NeuroImage: Clinical*, 19, 661–674.

4. Joseph, J. T., Vishwanath, R., & Praharaj, S. K. (2025). Efficacy and safety of accelerated transcranial magnetic stimulation for obsessive-compulsive disorder: A systematic review and meta-analysis. *Asian Journal of Psychiatry*, 106, 104420.

5. Roth, Y., Tendler, A., Arikan, M. K., et al. (2021). Real-world efficacy of deep TMS for obsessive-compulsive disorder: post-marketing data collected from twenty-two clinical sites. *Journal of Psychiatric Research*, 137, 667-672.

### Symptom Provocation and TMS

6. Bello, D., Jones, M., Gadiyar, I., et al. (2025). Symptom provocation and clinical response to transcranial magnetic stimulation: a systematic review and meta-analysis. *JAMA Psychiatry*.

### Theta Burst Stimulation

7. Kishi, T., Ikuta, T., Sakuma, K., et al. (2024). Theta burst stimulation for depression: a systematic review and network and pairwise meta-analysis. *Molecular Psychiatry*, 29(12), 3893-3899.

### Virtual Reality Therapy

8. Boeldt, D., McMahon, E., McFaul, M., & Greenleaf, W. (2019). Using Virtual Reality Exposure Therapy to Enhance Treatment of Anxiety Disorders: Identifying Areas of Clinical Adoption and Potential Obstacles. *Frontiers in Psychiatry*, 10, 773.

9. Felnhofer, A., Pfannerstill, F., Gänsler, L., et al. (2025). Barriers to adopting therapeutic virtual reality: the perspective of clinical psychologists and psychotherapists. *Frontiers in Psychiatry*, 16, 1549090.

10. Virtual Reality System to Increase Access to Exposure Therapy for Anxiety and OCD. ClinicalTrials.gov (NCT02713516).

### Exposure and Response Prevention

11. Foa, E. B., & McLean, C. P. (2016). The efficacy of exposure therapy for anxiety-related disorders and its underlying mechanisms: The case of OCD and PTSD. *Annual Review of Clinical Psychology*, 12(1), 1–28.

12. International OCD Foundation. (2025). Exposure and response prevention (ERP). https://iocdf.org/about-ocd/treatment/erp/

### fNIRS and Neuroimaging

13. Perera, M. P. N., Mallawaarachchi, S., Bailey, N. W., et al. (2023). Obsessive-compulsive disorder (OCD) is associated with increased electroencephalographic (EEG) delta and theta oscillatory power but reduced delta connectivity. *Journal of Psychiatric Research*, 163, 310-317.

### OCD Pathophysiology and Treatment

14. Mayo Foundation for Medical Education and Research. (2023). Obsessive-compulsive disorder (OCD). Mayo Clinic. https://www.mayoclinic.org/diseases-conditions/obsessive-compulsive-disorder/symptoms-causes/syc-20354432

15. Cleveland Clinic. (2025). OCD (obsessive-compulsive disorder): Symptoms & treatment. https://my.clevelandclinic.org/health/diseases/9490-ocd-obsessive-compulsive-disorder

16. National Institute of Mental Health. Obsessive-compulsive disorder (OCD). https://www.nimh.nih.gov/health/statistics/obsessive-compulsive-disorder-ocd

17. International OCD Foundation. (2024). Transcranial magnetic stimulation (TMS) for OCD. https://iocdf.org/about-ocd/treatment/tms/

### Advanced TMS Technology

18. Qi, Z., Liu, H., Jin, F., et al. (2025). A wearable repetitive transcranial magnetic stimulation device. *Nature Communications*, 16(1), 2731.

### Market Analysis

19. DelveInsight. Obsessive-Compulsive Disorder Market Report. https://www.delveinsight.com/report-store/obsessive-compulsive-disorder-market

### Clinical Practice References

20. Potomac Behavioral Solutions. Intensive Programs. https://www.pbshealthcare.com/intensive-programs

21. The Nexus Group. TMS Therapy in Pittsburgh. https://www.thenexusgrouppc.com/pittsburgh-tms/

---

## 📄 License

This project concept and documentation are for academic and research purposes. All rights reserved by the project team.

---

## 📧 Contact

For inquiries about this project or collaboration opportunities:

[Contact information to be added]

---

## Acknowledgments

- **BE772 Course Instructors** for guidance on neurotechnology device development
- **Reviewers and Judges** for recognizing this project with 2nd place
- **Academic Medical Center Collaborators** for clinical insights
- **OCD Patient Advocates** for sharing lived experiences that informed our design

---

**Last Updated**: February 2026  
**Project Status**: Conceptual Prototype - Seeking Development Partners and Funding

---

<div align="center">

### 🧠 Shaping Conscious Experience Through Precise, Adaptive Neuromodulation

*MindScape: Integrated VR-iTBS-fNIRS Platform for OCD Treatment*

</div>
