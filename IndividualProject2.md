# Project Proposal

**Degree:** BSc (Hons) Computer Science with Artificial Intelligence

**Project Title:** Machine Learning-Based Flood Risk Estimation and Risk-Aware Route Planning for Rural Nepal

## (a) Identify the problem the project is attempting to solve

### 1. Background and Motivation

Flooding is a recurring environmental hazard in Nepal, particularly during the monsoon season, when heavy rainfall, river overflow and flash floods can disrupt transportation networks and affect access to essential services. Rural communities may experience difficulties identifying alternative routes when roads are potentially exposed to flooding, particularly when travelling to hospitals, markets and other important destinations.

Conventional route-planning applications generally focus on finding the shortest or fastest route between two locations. However, these routes may pass through areas that are potentially vulnerable to flooding. Geographic Information Systems (GIS) and existing flood hazard maps can provide useful information about environmental exposure, but there is an opportunity to investigate how machine learning can be integrated with geographic data to estimate road-segment flood susceptibility and support risk-aware route selection.

This project aims to develop an AI-driven geospatial decision support system that combines machine learning, geographic information systems and graph-based route-planning algorithms to identify and compare alternative routes based on travel distance and estimated flood exposure. The system will focus on a selected flood-prone region of rural Nepal and will be developed as a research prototype rather than a real-time emergency navigation service.

The motivation for this project is to apply artificial intelligence and software engineering techniques to a meaningful environmental and accessibility problem in Nepal. It will also provide an opportunity to investigate how predictive machine learning models can contribute to practical decision-support applications rather than being used solely for classification or prediction.

### 2. Project Aims

The project aims to:

1. Investigate existing research and techniques in flood susceptibility modelling, geographic information systems, AI-based environmental risk assessment and risk-aware route planning.

2. Collect and preprocess suitable geographic and environmental datasets for a selected flood-prone region of Nepal, including road networks, elevation, terrain characteristics and available flood-related information.

3. Develop and evaluate a machine learning model to estimate flood susceptibility or relative vulnerability across road segments using geographic and environmental features.

4. Design and implement a graph-based route-planning algorithm that incorporates estimated flood susceptibility to generate alternative routes balancing travel distance with potential flood exposure.

5. Develop a web-based application that allows users to select locations, visualise estimated flood risk, compare alternative routes and understand the reasons behind route recommendations.

6. Evaluate the developed system by comparing machine learning-based risk-aware routing with conventional shortest-path routing and static GIS-based risk routing, assessing predictive performance, route exposure, travel distance and computational efficiency.

## (b) Identify the project's product and potential clients/users

### What will be produced at the end of the project?

The main product will be a functional web-based AI-driven geospatial decision support system for flood-aware route planning in a selected region of Nepal.

The application will include:

- An interactive geographic map displaying roads, terrain and estimated flood susceptibility.
- A machine learning model that estimates relative flood susceptibility for road segments.
- A route-planning function that accepts a starting point and destination.
- Conventional shortest-path and risk-aware route calculation.
- Visual comparison of alternative routes based on distance and estimated flood exposure.
- A configurable risk preference that allows users to explore the trade-off between shorter routes and lower estimated exposure.
- Explanations of why a route is recommended, including its distance and estimated flood exposure.

In addition to the software product, the project will produce a documented machine learning model, processed geographic dataset, evaluation results and an academic dissertation describing the research, implementation and limitations.

### Who would find it useful?

Potential users and beneficiaries include:

- Residents of rural and flood-prone communities in Nepal who need to understand alternative travel routes.
- Travellers who need to consider potential flood exposure when planning journeys.
- Local authorities and disaster risk management organisations interested in geographic risk visualisation and route accessibility.
- Researchers and students investigating AI-based environmental risk assessment, GIS and disaster management.
- Organisations involved in community accessibility and disaster preparedness who may benefit from a prototype demonstrating risk-aware route planning.

The application will be a research decision-support prototype and will not guarantee that a recommended route is safe during an actual flood.

## (c) Identify the activities and resources that will be carried out to help solve the problem

The project will involve research, data collection, machine learning development, algorithm design, software implementation, testing and evaluation.

### Literature Review

A literature review will be conducted into several relevant areas:

- Flood susceptibility prediction and flood hazard assessment.
- Machine learning techniques for environmental risk prediction.
- GIS and geospatial data analysis.
- Geographic road network modelling and graph theory.
- Shortest-path algorithms, including Dijkstra and A*.
- Risk-aware and multi-criteria route planning.
- Existing flood hazard mapping and route-planning applications.
- AI-based disaster management and decision-support systems.

The literature review will identify existing approaches, their limitations and potential opportunities for improvement. It will also inform the selection of suitable machine learning models, datasets and evaluation methods.

### Fact Finding and Data Collection

Fact finding will be conducted to identify suitable datasets and establish the feasibility of the proposed system.

Potential data sources will include OpenStreetMap for road networks, elevation datasets such as NASA SRTM, available flood hazard information from relevant Nepalese and international organisations, and rainfall or environmental datasets where available.

A suitable flood-prone study area will be selected based on data availability and the feasibility of processing and evaluating the system.

The collected data will be assessed for geographic coverage, accuracy, resolution, licensing and suitability for machine learning.

### Research and Investigation

The project will investigate how machine learning can estimate flood susceptibility using geographic and environmental features.

Candidate models will include Logistic Regression, Random Forest and potentially gradient boosting methods.

Research will also investigate how predicted flood susceptibility can be incorporated into graph-based route-planning algorithms.

The project will compare conventional shortest-path routing, static GIS-based risk routing and machine learning-based risk-aware routing to investigate whether the proposed approach provides useful improvements.

Questionnaires or interviews may be considered if user feedback is required to evaluate the usability and presentation of route recommendations. Any such research involving participants will be subject to the university's ethical approval requirements.

### Design and Development of the Software Product

The system will be developed in stages.

First, geographic datasets will be collected and processed to construct the road network and extract relevant environmental features.

Second, a machine learning model will be developed to estimate flood susceptibility across road segments.

Third, a graph-based route-planning algorithm will be implemented to incorporate estimated flood susceptibility into route selection.

Finally, a web application will be developed to integrate the model and routing functionality into an interactive map-based interface.

The proposed technologies include:

- Python for machine learning and geographic data processing.
- Scikit-learn for model development and evaluation.
- GeoPandas and Rasterio for geospatial data processing.
- NetworkX for graph construction and route-planning algorithms.
- FastAPI for backend API development.
- React for frontend development.
- Leaflet for interactive mapping.
- PostgreSQL with PostGIS for geographic data storage, if required.
- Git and GitHub for version control.

The final selection of technologies may be adjusted following the literature review and data feasibility assessment.

### Testing

Testing will be conducted throughout development to ensure that the system operates correctly.

This will include:

- Testing geographic data processing and road network construction.
- Testing machine learning model prediction and integration.
- Testing shortest-path and risk-aware route calculations.
- Testing backend API functionality.
- Testing frontend map interaction and route visualisation.
- Testing invalid inputs and cases where no suitable alternative route exists.
- Testing system performance and computational efficiency.

### User Testing

If feasible, a small number of users may be asked to interact with the prototype and provide feedback on the clarity of the map, route comparison and explanations.

User testing will focus on usability and interpretation of the decision-support information rather than validating the real-world safety of routes.

### Evaluation

The project will be evaluated through both machine learning performance and route-planning performance.

The machine learning model will be assessed using appropriate metrics such as precision, recall, F1-score and ROC-AUC, depending on the dataset and prediction task.

The routing system will be evaluated by comparing alternative approaches in terms of:

- Total route distance.
- Estimated flood exposure.
- Reduction in estimated exposure compared with conventional routing.
- Computational time.
- Availability of alternative routes.
- Trade-offs between travel efficiency and estimated risk.

The results will be critically analysed to determine the usefulness, limitations and potential improvements of the proposed system.

### Resources Required

The project will primarily use open-source software and publicly available geographic datasets.

Required resources include:

- A computer capable of software development and machine learning experiments.
- Python and relevant machine learning and geospatial libraries.
- A development environment such as VS Code or PyCharm.
- QGIS for geographic data inspection and analysis.
- PostgreSQL/PostGIS if geographic database storage is required.
- React, FastAPI and Leaflet for application development.
- OpenStreetMap, elevation data and suitable flood-related datasets.
- GitHub for version control and project documentation.
- Academic resources available through the University of Huddersfield Library.

The availability and suitability of the required datasets will be investigated at the beginning of the project.

## (d) Short time plan for the 30-week duration

| Weeks | Activities |
|---|---|
| 1–3 | Discuss and refine the proposal with the supervisor, define the research problem, identify the study area and establish project requirements. |
| 4–6 | Conduct literature review, investigate existing approaches and identify suitable geographic and environmental datasets. |
| 7–9 | Collect and preprocess datasets, perform geographic analysis and develop the road network representation. |
| 10–12 | Conduct feature engineering, establish baseline models and develop initial machine learning experiments. |
| 13–15 | Train, evaluate and refine the machine learning model for flood susceptibility estimation. |
| 16–18 | Implement graph-based route planning, conventional shortest-path routing and risk-aware routing algorithms. |
| 19–22 | Develop the backend, interactive map interface and route comparison functionality. |
| 23–25 | Integrate the machine learning model with the routing system and complete the main application functionality. |
| 26–27 | Conduct software testing, scenario-based evaluation and comparative experiments. Carry out optional user testing if approved and feasible. |
| 28 | Analyse evaluation results, identify limitations and discuss possible improvements. |
| 29–30 | Complete the dissertation, final documentation, demonstration and project submission. |

**Project outcome:** A working AI-driven geospatial route-planning prototype, a machine learning model for flood susceptibility estimation, a comparative evaluation and a final academic dissertation.