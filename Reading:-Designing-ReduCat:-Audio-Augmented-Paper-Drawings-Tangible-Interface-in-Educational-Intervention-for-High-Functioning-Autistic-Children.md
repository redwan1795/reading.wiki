# BibTex

@inproceedings{Alessandrini:2016:DRA:2930674.2930675,
 author = {Alessandrini, Andrea and Loux, Victor and Serra, Gabriel Ferreira and Murray, Cormac},
 title = {Designing ReduCat: Audio-Augmented Paper Drawings Tangible Interface in Educational Intervention for High-Functioning Autistic Children},
 booktitle = {Proceedings of the The 15th International Conference on Interaction Design and Children},
 series = {IDC '16},
 year = {2016},
 isbn = {978-1-4503-4313-8},
 location = {Manchester, United Kingdom},
 pages = {463--472},
 numpages = {10},
 url = {http://doi.acm.org/10.1145/2930674.2930675},
 doi = {10.1145/2930674.2930675},
 acmid = {2930675},
 publisher = {ACM},
 address = {New York, NY, USA},
 keywords = {Audio-Augmented paper, drawings, high-functioning autism, interaction design, prototyping, tangible user interface},
} 

## Summary

1. Paper discusses ReduCat, audio augmented paper drawing a tangible user interface system. The system records audio snippets on standard paper drawings using a tangible user interface that can be shared between the therapist and the child.

2.  The paper highlights the qualities and benefits of using tangible audio augmented artifacts in educational intervention for children with ASD. 

3. Children on the low-functioning (LF) end of the spectrum usually have little or no language use, severe intellectual disability, and little awareness of other people and their expectations. Children on the high-functioning (HF) end of the spectrum typically exhibit functional social and communicative abilities along with higher cognitive abilities 

4.  aim is to provide a novel tool and a new approach for caregivers (therapists, special education teachers or even parents) to present and discuss social stories or similar materials with HF children on the autistic spectrum. This paper presents the development of a tangible user interface for situated authoring of custom audio-augmented paper drawings social stories.

5. An important contribution of this work is a long-term field development of the ReduCat educational authoring system, involving a diverse range of stakeholders, and centres in two countries.

6. Many of these computer-based interventions are grounded on the cognitive-behavioural therapy (CBT) procedure, based on applied behaviour analysis principles [15,25]. Computer-based interventions include virtual reality [22,26], robotics [10,21], tabletop computer interfaces [16], tangible artefacts [3,11–13,23], mobile applications on tablet computers [16,36], and wearable devices.

## Literature Review provided

1. Back et al [6] described an augmented book that uses radio frequency identification. 

2. TinkerLamp [37] used fiducial markers to build paper-based interfaces for tangible simulations. LuminAR also uses fiducial markers to build tangible interactions [24]. 

3. Piper et al [27] proposed the use of a digital pen for audio annotation of paper-based materials. 

4. Raffle et al. [31] Jabberstamp tool allows for repeated audio imprinting on a sheet of paper, enabling children to attach recorded audio cues to drawings and encouraging users to communicate, create narratives, and even devise games outsiders can interact with, whether singly or collaboratively with other children. 

5. Such studies should be considered in light of Prieto et al. [28] review of augmented paper systems in educational settings, where their ability to accommodate a variety of classroom settings and activities were noted. 
For a review of prototyping interactions practices and challenges in designing tangible user interfaces, refer to [1,2]. 

## Design Process

1. Authors observed that often either the child or the therapist wrote down on the sheet of paper or on the child’s notebook a description of the contents of the social story cards. These descriptions were intended to act as a memory aid for the continuation of the activity at a later time, or for parents to become aware of their child’s educational rehabilitation activities. 

2. field research study conducted via participant observation at three centres across Scotland and Italy.  Observation participants were children (714) ranging from mid to high functioning, and therapists ranging from new (less than two years) to expert (more than five years). 

3. the project stakeholders appreciated the use of the paper component because of its simplicity and ease of use, for its expressive potential, and for its ability to be shared. 

4. The research team (composed of an interaction designer, a senior human-computer interaction researcher, a cognitive science researcher, and a product designer).

5. According to the project stakeholders, handling physical-digital artefacts rather than digital computer representations offers several benefits for children with autism and their therapist.

6. 
Design objective 1: augment standard paper drawings with the possibility of recording audio from the child and therapist’s oral narration. Therapists could then create educational activities involving the child’s voice presenting the stories on paper without the need to write on the paper (although writing may still be a possibility if needed). 

Design objective 2: embed computation capabilities into tangible artefacts, making the “computer” disappear from the child experience. This would maintain the natural interaction between child and therapist, thus reducing child distraction.

Design objective 3: ensure ease of use. The therapist should be able to easily use and configure the system.

7. The child and the therapist collaborate to draw with standard pens on a standard blank sheet of paper. When the system is placed over a sheet of paper drawing, it captures and understands the sheet’s content drawn under it. The child starts recording the story with their own voice. The system couples the drawn captured section with the child’s own voice. The therapist moves and records their voice on another area of the drawing. The child listens to their own voice by replacing the system where they recorded their voice and activating the playback of the audio. 

8. proof-of-concept used a few sensors, several electronic components, and a sheet of paper with a social story printed on it. The sensors were used to recognize the drawing on the sheet of paper.  model of interaction enhanced the imaginative expression of the paper medium, and could better support the collaborative interaction between the therapist and the child. 
9. The new prototype was based on redesigned miniaturized electronics embedded on an engineered 3D printed “cat head” shape.
10. The software’s system, running on the embedded tiny microcontroller, detects and captures drawing scenes 
Figure 1 First Prototype (Left – circuit board; Right – interactive mock-up) and generates events in their presence. This functionality was implemented by using vision sensors. The software running the system reduced the incidence of missed detection, increasing the stability of the drawing-detecting process. The Arduino Integrated Development Environment (IDE) was used for combining components with specific functionalities, such as audio, tracking and user interface
11. Several challenges become apparent i.e.
a. reducing volume in order to aid graspability was still a concern. 
b.  concerns over the prototype’s power system, in which different electronics components required their own separate batteries. 
c. poor space management, and increased its weight. It was therefore decided that all the electronics and consequently the power system had to be refined
d. the definition of the ratio between audio quality and recording time had to be settled. It was decided, through several iterations, to settle upon 8 kHz and 1 minute respectively, privileging audio quality over recording time.
e.  user safety issues were considered in light of the prototype’s components being prone to overheating.
f. prototype was subject to a heuristic evaluation by experts on autism from different backgrounds, consisting of psychology, engineering, design, and computer science. 