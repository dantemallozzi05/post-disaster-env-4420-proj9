# post-disaster-env-4420-proj9

## 1. Project Overview

This project focuses on creating a hurricane-damaged environment in Unreal Engine 5.8 (UE5) for future unmanned aerial vehicle (UAV) and ground-robot search-and-rescue experiments.

The environment represents the aftermath of a hurricane and incorporates residential and commercial buildings, roads, parking lots, open areas, vegetation, flooding, damaged infrastructure, debris, humans, and animals. These elements create a simulated disaster environment that can support research involving autonomous navigation, obstacle avoidance, survivor detection, and search-and-rescue operations.

### Demo Recording
A link to the demo recording of the map is located at: `https://drive.google.com/drive/folders/1mf95TJkFce3sUMNk0TY6HeEeKNT1nDWZ?usp=sharing`

## 2. Project Objectives
The main objectives of this project are to:
- Create a large, navigable residential environment.
- Develop roads, open areas, and surrounding terrain.
- Incorporate at least 10 different disaster-related objects or effects.
- Represent realistic hurricane damage, including flooding, fallen trees, damaged buildings, overturned vehicles, and debris.
- Establish designated starting locations for UAVs and ground robots.
- Incorporate designated survivor locations throughout the environment.
- Include human and animal models to represent potential search-and-rescue targets and environmental realism.
- Provide a reusable environment for robotics and artificial intelligence experiments.
- Document the environment's development, implementation, limitations, and potential improvements.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Unreal Engine 5.8 | Environment creation, level design, landscaping, and simulation |
| Unreal Engine Blueprints | Character behavior and animation integration |
| Fab Marketplace | Acquisition of 3D models, materials, textures, and animations |
| Quixel Megascans | Realistic environmental assets and surface materials |
| Git | Version control and collaborative development |
| GitHub | Project storage, collaboration, and documentation |
| Git LFS | Storage and version control of large Unreal Engine binary assets |

## 4. Environment Design and Development

### 4.1 Initial Environment Layout

**Status:** Complete

The initial environment was designed to represent a residential and urban community affected by a hurricane. The layout includes residential houses, apartment buildings, commercial structures, roads, parking lots, and open spaces. Buildings and infrastructure were positioned to create a realistic community layout while providing different areas for search-and-rescue operations.

### 4.2 Terrain and Landscaping

**Status:** Complete

The surrounding terrain was developed using Unreal Engine's landscaping tools and third-party landscape materials. Grass, trees, and other vegetation were incorporated throughout the environment to improve realism.

### 4.3 Roads and Infrastructure

**Status:** Complete

The environment includes a road network connecting residential areas, commercial buildings, parking lots, and other locations throughout the map. Streetlights, utility poles, vehicles, and other infrastructure were incorporated to represent an urban locations.

### 4.4 Hurricane Damage

**Status:** Complete

Disaster-related objects and effects were incorporated throughout the environment to represent the aftermath of a hurricane. These elements provide visual realism and introduce potential obstacles for future search-and-rescue experiments.

The following disaster-related objects and effects are represented in the environment:

|  | Disaster Object or Effect | Purpose |
|---|---|---|
| 1 | Flooded areas | Represent water accumulation following heavy rainfall |
| 2 | Fallen trees | Represent vegetation damage and potential navigation obstacles |
| 3 | Damaged buildings | Represent structural damage caused by the hurricane |
| 4 | Overturned vehicles | Represent displaced vehicles and road obstructions |
| 5 | Wrecked vehicles | Represent damage to vehicles following the disaster |
| 6 | Brick ruins | Represent damaged masonry and structural collapse |
| 7 | Steel scrap piles | Represent scattered metal debris |
| 8 | Broken pavement and tile debris | Represent damaged surfaces and infrastructure |
| 9 | Construction materials and scattered supplies | Represent displaced materials and miscellaneous debris |
| 10 | Rubble piles | Represent accumulated debris from damaged structures |
| 11 | House debris | Represent destruction and debris surrounding residential buildings |

### 4.5 Survivor Locations and Human Models

**Status:** Complete

Designated survivor locations were incorporated throughout the environment to represent potential targets for future search-and-rescue operations. Flags, backpacks, and location markers were used to identify designated target locations. Human character models were also incorporated to represent survivors within the disaster environment. Selected human characters were configured with animations to introduce movement and improve realism.

### 4.6 Animal Models and Animations

**Status:** Complete

Several animal models were incorporated throughout the environment to represent domestic animals and wildlife that may be present following a natural disaster. Animal models include dogs, cats, chickens, wolves, deer, foxes, crows, and pigs. Selected animal models include animations to introduce movement within the environment.

### 4.7 UAV and Ground Robot Starting Locations

**Status:** Complete

Designated starting locations were established for future UAV and ground robot experiments. Location markers were used to identify these positions within the environment.

The UAV starting location provides a reference point for future aerial exploration, while the ground robot starting location provides a reference point for ground-based navigation and search operations.

These locations can support consistent initialization conditions for search-and-rescue experiments.

### 4.8 Final Environment Integration

**Status:** Complete

The environment's buildings, roads, terrain, vegetation, disaster-related objects, survivor locations, animal models, and starting locations were integrated into the final Unreal Engine map.
The final environment is located at: `HurricaneCityReplica/Content/Hurricane_Map_Main.umap`
Earlier development maps and backup versions are also included in the repository.

## 5. Assets and Resources
| Asset | Source | Purpose |
|---|---|---|
| Light Foliage | MYTHRA TECH | Add vegetation around Map |
| Modular Urban houses | Replex | Our Houses, and Apartments around the map |
| Pavement floor tiles pile | matousekfoto | Small Rubble Details |
| South Stack Rubble Scan | commonspence| Small Rubble Details |
| Wood Utility Poles | Eleanie | Electricity Poles |
| Construction Site VOL. 1 - Supply and Material Props | Dekogon Studios| Scattered around map, looks like debris |
| Modern Street Props - 16 Pieces | Infinite Polygon Studio | Used the streetlights for light|
| Shipping Container PBR (UE5 SAMPLE) | Sayantan Biswas |  |
| Vehicle Variety Pack | Switchboard Studios | Vehicles in parking lots, roads, and flipped from hurricane |
| Uncut Grass | Quixel Megascans | The floor of our map uses this asset|
| Simple Water Puddles (Free) | JVAD3D Models | Create Flooding |
| MetaRoad: CitySample Pack| udrive | Road texture |
| Landscape Material MW Landscape Auto Material | MAWI United| Landscaping textures|
| Landscape Pro 2.0 Auto-Generated Material | STF3d | Landscaping textures |
| Office Building 001 | Alex Korotkin | Used for highrise texture |
| 5 Different Flag Assets | Incg5764 | Used for target location markers |
| Minimalist Blue and Orange Fabric Backpack | dimension Dazzle | Used with flags to mark survivor locations |
| Red car wreck | Axonite | Used for flooding damage to local vehicles|
| Rusty steel scrap pile | matousekfoto | Used for debris replication |
| Brick arcs barn ruin | matousekfoto | Used to replicate debris |
| Location Pin 3D Model – Low Poly Map Marker | PabloStudio1 | Used to mark survivor locations, as well as UAV / rover start locations |
| Quarry House Debris Scan | commonspence | Used to place debris amongst buildings |
| Building | Chtazi Nazka | Another type of skyscraper |
| Modern Female Character | Alpen Wolf | For survivor model |
| Various Attitudes Animations | Motion Cast | For survivor animations |
| German Shepherd 3D Dog Model | RetroStyle Games| Dog Model |
| Cat (Silver British Shorthair cat) | 3DCreator3527 | Cat Model |
| Handpainted rooster and hen | Enkarra3D | Chicken Model |
| Scanned 3D People Pack | Render People | Different survivor models and animations |
| ANIMAL VARIETY PACK | PROTOFACTOR INC| Wolf, doe, stag, fox, crow, pig models |
| Buildings | Elbolillo | Extra building textures |


## 6. Challenges and Limitations

### 6.1 Unreal Engine Performance on macOS
Unreal Engine 5 presented hardware constraints on macOS, particularly with memory usage and available disk storage. These limitations made it difficult to work with a large environment and install additional city-generation plugins.

### 6.2 Team Communication
Inconsistent communication made it more difficult to coordinate tasks, share progress, and identify blockers.

### 6.3 Computational Resources
The team explored the possibility of using Clemson University's Palmetto Cluster to address local hardware limitations. However, configuring Unreal Engine within the available computing environment and coordinating interactive development sessions presented additional challenges. As a result, the final environment was developed using local computers.

### 6.4 Project Scheduling
Development began later than ideal because of competing commitments and other responsibilities.

## 7. Lessons Learned and Future Improvements
Throughout the development process, the team gained experience in Unreal Engine environment development, asset integration, animation, landscaping, and version control. We also learned how to establish clear responsibilities and development tasks for each team member early in the project, regularly test the project across different computers to identify missing dependencies and compatibility issues, and maintain consistent communication between team members and different teams. 

## 8. Current Project Status
| Deliverable | Status | Description |
|---|---|---|
| Unreal Engine environment | Complete | Integrated hurricane-damaged environment |
| Residential and urban layout | Complete | Buildings, roads, parking lots, and open areas |
| Terrain and landscaping | Complete | Grass, vegetation, and landscape materials |
| At least 10 disaster-related objects or effects | Complete | Documented in Section 4.4 |
| Navigable environment | Complete | Environment designed for aerial and ground-based exploration |
| UAV starting location | Complete | Designated aerial vehicle starting position |
| Ground robot starting location | Complete | Designated ground vehicle starting position |
| Survivor locations | Complete | Designated search-and-rescue target locations |
| Human and animal models | Complete | Models and selected animations integrated into the environment |
| Screenshots/demonstration video | Complete | Visual documentation of the final environment |
| Project documentation | Complete | README, implementation details, asset attribution, and limitations |

### 8.1 Final Environment Map

The final integrated Unreal Engine environment can be found at: `HurricaneCityReplica/Content/Hurricane_Map_Main.umap`


## 9. How to Open the Project
### 9.1 Prerequisites
- Unreal Engine 5.8
- Git
- Git Large File Storage (Git LFS)
- Sufficient available disk space for the project and generated Unreal Engine files

The project's Content folder is about 13 GB.

### 9.2 Clone the Repository
Install Git LFS before cloning the repository.

Run the following commands:
```bash
git lfs install

git clone https://github.com/dantemallozzi05/post-disaster-env-4420-proj9.git

cd post-disaster-env-4420-proj9

git lfs pull
```

### 9.3 Open the Unreal Engine Project

1. Navigate to the `HurricaneCityReplica` folder.
2. Locate the Unreal Engine project file (`.uproject`) and open the project using Unreal Engine 5.8
4. Allow Unreal Engine to compile shaders and generate any necessary cache files.
5. Open the Content Browser.
6. Locate and open `Hurricane_Map_Main`.
7. Explore the environment using the editor viewport or Play mode.

### 9.4 Troubleshooting

If assets, materials, or textures appear missing:

1. Confirm that Git LFS is installed.
2. Run `git lfs pull` from the repository root.
3. Verify that all required asset folders are present in the Content directory.
4. Confirm that the correct Unreal Engine version is being used.
5. Allow shader compilation to finish.
6. Restart Unreal Engine and reopen the final map.

The repository includes the uploaded project assets. Additional downloads may be necessary if any third-party dependencies are unavailable or require separate installation.

### 9.5 Alternative download
If issues continue to appear, download the project using the zip file provided: 
`https://drive.google.com/file/d/1PfmuBwumSSn4KGEZrQkl9rPDWrc4F2Rr/view?usp=sharing`
