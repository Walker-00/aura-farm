# Myanmar Agriculture Intelligence KB — Sources & Provenance

_Generated 2026-06-19. 122 embedded references + 76 catalogued sources + 3 live connectors._

All Myanmar text is **UTF-8 Unicode (never Zawgyi)**. On merge conflicts the KB keeps its own value; disagreements are logged in `conflicts.json`.

## 1. Base corpora

- **Qwen Myanmar Agri Dataset v10** — base corpus normalized into the 13-file KB (crops, timelines, varieties, phenology). _compiled secondary source; many numeric fields flagged E pending verification_
- **open_code Myanmar Agriculture datasets** — merged for breadth; my values win on conflict (logged in conflicts.json). _20 source files + 9 auxiliary decision-engine datasets (data/extensions/)_

## 2. Live connectors

| Source | Organization | Feeds | Access | Link |
|---|---|---|---|---|
| NASA POWER Climatology API | NASA Langley (LaRC) | weather_profiles | live network fetch | [link](https://power.larc.nasa.gov/api/temporal/climatology/point) |
| PPD Pesticide Registry | Plant Protection Division, MOALI (Myanmar) | pesticides | connector bundle (open_code) | [link](https://www.ppd.gov.mm/) |
| CSO Market Prices | Central Statistical Organization (Myanmar) | market_prices | connector bundle (open_code) | [link](https://www.csostat.gov.mm/) |

## 3. Research tooling

- **Tavily / Exa web search & extract** — web research overlays (crops/pests/diseases/soils/market/farming_practices).
- **farming-expert skill** — agronomy guidance for crop enrichment (growth stages, rotation, nutrient removal).

## 4. Catalogued public sources (76)

| Source | Organization | Type | Datasets | Link |
|---|---|---|---|---|
| ADB Data Library - Myanmar | Asian Development Bank | Development Database | crops, irrigation, locations, market_prices | [link](https://data.adb.org/) |
| ADB Myanmar Agriculture Development Support Project | Asian Development Bank | Development Project | irrigation | [link](https://www.adb.org/news/adb-help-improve-irrigation-agriculture-production-myanmar) |
| ADPC Rice Mapping Initiative - Myanmar | Asian Disaster Preparedness Center | Satellite Monitoring | crop_calendar | [link](https://api-myanmar-me-servir.adpc.net/) |
| CABI BioProtection Portal | CABI | Product Database | pests | [link](https://bioprotectionportal.com/) |
| CABI Compendium Disease Datasheets | CABI | Encyclopedic Database | diseases | [link](https://www.cabidigitallibrary.org/product/QC) |
| CABI Compendium Image Library | CABI | Image Database | images_labels | [link](https://www.cabidigitallibrary.org/product/QC) |
| CABI Myanmar Country Archive | CABI | Research Archive | pests | [link](https://www.cabi.org/?country=myanmar) |
| PlantwisePlus Knowledge Bank | CABI | Open Access Database | pests | [link](https://www.cabi.org/planetwise) |
| CGSpace - CGIAR Repository | CGIAR | Research Repository | crops, diseases, farming_practices, market_prices, pests | [link](https://cgspace.cgiar.org/) |
| Average Retail Prices of Selected Commodities at Yangon | Central Statistical Organization | Government Statistics | crops | [link](https://www.csostat.gov.mm/Statistics/MarketPrice) |
| Central Statistical Organization - Market Prices | Central Statistical Organization | Government Statistics | market_prices | [link](https://www.csostat.gov.mm/Statistics/MarketPrice) |
| Myanmar Agricultural Statistics (2014-2015 to 2022-2023) | Central Statistical Organization, Ministry of Planning and Finance | Official Government Publication | crops | [link](https://www.csostat.gov.mm/FileUpload/cso/FileDownload/Myanmar%20Agricultural%20Statistics%20(2014-2015%20to%202022-2023).pdf) |
| CABI Crop Protection Compendium | Centre for Agriculture and Bioscience International (CABI) | Encyclopedic Database | pests | [link](https://www.cabidigitallibrary.org/product/QC) |
| Overview of Pesticide Market and Registration in Myanmar | ChemLinked | Industry Report | pesticides | [link](https://agrochemical.chemlinked.com/agropedia/overview-pesticide-market-and-registration-myanmar) |
| Directorate of Water Resources and Improvement of River Systems | DWIR | Government Department | irrigation | [link](https://www.dwir.gov.mm/) |
| Department of Agriculture Fertilizer Registration System | Department of Agriculture, MOALI | Government Registry | fertilizers | [link](https://www.myanmartradeportal.gov.mm/en/procedure/57) |
| Department of Meteorology and Hydrology Myanmar | Department of Meteorology and Hydrology | Government Weather Service | weather_profiles | [link](https://www.moezala.gov.mm/) |
| 2014 Census Township Reports | Department of Population, Ministry of Labour, Immigration and Population | Census Data | locations | [link](https://themimu.info/township-profiles) |
| Sentinel-1 SAR Imagery | ESA / Copernicus | Satellite Imagery | images_labels | [link](https://search.asf.alaska.edu/) |
| Rice Productivity in Myanmar: Assessment of the 2024 Dry Season | EU Knowledge for Policy / IFPRI | Policy Research | crops | [link](https://knowledge4policy.ec.europa.eu/publication/rice-productivity-myanmar-assessment-2024-dry-season_en) |
| Copernicus Climate Data Store | European Centre for Medium-Range Weather Forecasts | Climate Database | weather_profiles | [link](https://cds.climate.copernicus.eu/) |
| Copernicus Sentinel-2 Satellite Imagery | European Space Agency (ESA) | Satellite Imagery | images_labels | [link](https://dataspace.copernicus.eu/) |
| FAOSTAT Fertilizers by Nutrient/Product | FAO | Global Database | fertilizers | [link](https://www.fao.org/faostat/en/#data/EF) |
| FAOSTAT Pesticides Use | FAO | Global Database | pesticides | [link](https://www.fao.org/faostat/en/#data/EP) |
| FAO Myanmar Agricultural Calendar | FAO Data in Emergencies Hub | Reference Document | crop_calendar | [link](https://data-in-emergencies.fao.org/documents/d4921f20e28d423e838e2a91a3e923ce) |
| Myanmar Agricultural Calendar | FAO Data in Emergencies Hub | Reference Document | crops | [link](https://data-in-emergencies.fao.org/documents/d4921f20e28d423e838e2a91a3e923ce) |
| Farm Link Myanmar - Agrochemical Products | Farm Link Co., Ltd. | Private Sector Catalog | pesticides | [link](https://www.farmlinkmyanmar.com/) |
| FAOSTAT Crops and Livestock Products | Food and Agriculture Organization (FAO) | International Database | crops | [link](https://www.fao.org/faostat/en/#data/QCL) |
| Farming Systems in Myanmar | GRET (French NGO) | Research Report | farming_practices | [link](https://gret.org/wp-content/uploads/2021/12/Farming_System_in_Myanmar_eng.pdf) |
| General Administration Department Township Reports 2019 | General Administration Department, Ministry of Home Affairs | Government Report | locations | [link](https://themimu.info/township-profiles) |
| Google Earth Engine - Myanmar Land Cover | Google | Cloud Platform | images_labels | [link](https://earthengine.google.com/) |
| Asia and the Pacific Food Security Portal | IFPRI | International Database | market_prices | [link](https://asia.foodsecurityportal.org/) |
| Myanmar Agricultural Performance Survey (MAPS) | IFPRI | Research Survey | crop_calendar | [link](https://myanmar.ifpri.info/) |
| Myanmar Administrative Boundary GIS Data | IGISMAP | GIS Data Portal | locations | [link](https://www.igismap.com/download-myanmar-administrative-boundary-gis-data-for-states-districts-and-more) |
| Myanmar Soil Distribution Data | IKCEST - UNESCO | Soil Dataset | soils | [link](https://ikcest-drr.data.ac.cn/data/974b8) |
| SoilGrids - Global Gridded Soil Information | ISRIC | Global Soil Map | soils | [link](https://soilgrids.org/) |
| WoSIS - World Soil Information Service | ISRIC - World Soil Information | Global Soil Database | soils | [link](https://isric.org/explore/wosis) |
| Irrigation and Water Utilization Management Department | IWUMD, Ministry of Agriculture, Livestock and Irrigation | Government Department | irrigation | [link](https://myanmarwaterportal.com/pages/irrigation-and-water-utilization-management-department-iwumd/) |
| IFPRI Myanmar Datasets | International Food Policy Research Institute | Research Data | crops, farming_practices, market_prices | [link](https://myanmar.ifpri.info/) |
| IRRI Myanmar Rice Research | International Rice Research Institute | Research Institution | crops | [link](https://www.irri.org/where-we-work/myanmar) |
| IRRI Rice Disease Information | International Rice Research Institute | Research Institution | diseases | [link](https://www.irri.org/rice-knowledge-bank) |
| Production and Trade of Major Crops in Myanmar | Japan International Research Center for Agricultural Sciences | Research Report | crops | [link](https://www.jircas.go.jp/en/publication/research_results/2014_d01) |
| LIFT Fund Myanmar - Project Data | Livelihoods and Food Security Trust Fund | Donor Fund Database | crops, farming_practices, irrigation | [link](https://www.lift-fund.org/) |
| Myanmar Commodity Exchange System | MICTDC / UMFCCI | Commodity Exchange | market_prices | [link](https://mictdc.com.mm/myanmar-commodity-exchange-system) |
| Joint Market Monitoring Initiative | MIMU / WFP | Market Monitoring | market_prices | [link](https://themimu.info/joint-market-monitoring-initiative) |
| Market Analysis Unit - Market Price Reports | Market Analysis Unit (OCHA partner) | Market Monitoring | market_prices | [link](https://reliefweb.int/report/myanmar/market-analysis-unit-market-price-report-october-2025) |
| Myanmar Agriculture Development Strategy and Investment Plan (2018-23) | Ministry of Agriculture, Livestock and Irrigation | Government Policy | farming_practices | [link](https://leap.unep.org/en/countries/mm/national-legislation/myanmar-agriculture-development-strategy-and-investment-plan-2018) |
| Sown Area, Harvested Area and Production of Major Crops 2023-2024 | Ministry of Agriculture, Livestock and Irrigation | Official Government Data | crops | [link](https://www.moali.gov.mm/en/agricultural/2023-10-19t1058270630) |
| MIMU Baseline Data Repository | Myanmar Information Management Unit | Humanitarian Data | crops, locations, market_prices, weather_profiles | [link](https://themimu.info/) |
| MIMU Photo Archive | Myanmar Information Management Unit | Photo Database | images_labels | [link](https://photo.themimu.info/) |
| MIMU Township Profiles | Myanmar Information Management Unit | Geospatial Database | locations | [link](https://themimu.info/township-profiles) |
| MIMU Township Profiles Dashboard | Myanmar Information Management Unit | Interactive Dashboard | locations | [link](https://themimu.info/mimu-township-profiles-dashboard) |
| MIMU Village Level State/Region Maps | Myanmar Information Management Unit | Geospatial Maps | locations | [link](https://themimu.info/gis-resources) |
| Myanmar Township Boundaries MIMU v9.4 | Myanmar Information Management Unit | Geospatial Dataset | locations | [link](https://data.humdata.org/dataset/4240673d-33e0-4e45-b8c5-2eadde2ebb22) |
| Agricultural Extension for Uplands - Myanmar | Myanmar Institute for Integrated Development | Extension Guide | farming_practices | [link](https://www.mmiid.org/wp-content/uploads/2019/10/Upland-Chapter-English.pdf) |
| Sloping Agricultural Land Technology (SALT) Guidelines | Myanmar Institute for Integrated Development | Extension Document | farming_practices | [link](https://policycommons.net/artifacts/2044563/annex-1/2797002/) |
| NASA POWER (Prediction of Worldwide Energy Resources) | NASA | Satellite Weather Data | weather_profiles | [link](https://power.larc.nasa.gov/) |
| National Archives of Myanmar | National Archives Department | Historical Archive | crops, farming_practices | [link](https://www.nam.gov.mm/) |
| Integrated Water Resources Management in Myanmar - Ecology of Rivers, Lakes, and Reservoirs | Norwegian Institute for Water Research (NIVA) | Research Report | irrigation | [link](https://www.researchgate.net/publication/370425601) |
| Soil Types of Myanmar | Open Development Myanmar | Geospatial Dataset | locations | [link](https://data.opendevelopmentmyanmar.net/en/dataset/soil-types-of-myanmar) |
| Soil Types of Myanmar - Open Development Myanmar | Open Development Myanmar | Geospatial Dataset | soils | [link](https://data.opendevelopmentmyanmar.net/en/dataset/soil-types-of-myanmar) |
| OpenStreetMap Myanmar Extract | OpenStreetMap Foundation | Open Geospatial Data | locations | [link](https://download.geofabrik.de/asia/myanmar.html) |
| Myanmar Registered Pesticide List | Plant Protection Division, Department of Agriculture | Government Registry | pesticides | [link](https://ppd.doa.gov.mm/index.php/licenselist) |
| Plant Protection Division Plant Health Data | Plant Protection Division, Department of Agriculture | Government Service | diseases | [link](https://ppd.doa.gov.mm/) |
| Plant Protection Division Registered Pesticide List | Plant Protection Division, Department of Agriculture | Government Registry | pests | [link](https://ppd.doa.gov.mm/index.php/licenselist) |
| Smart Agriculture Practices in Myanmar | ResearchGate | Research Presentation | farming_practices | [link](https://www.researchgate.net/publication/377595724) |
| CHIRPS - Climate Hazards Group InfraRed Precipitation with Station data | UC Santa Barbara | Satellite Precipitation | weather_profiles | [link](https://www.chc.ucsb.edu/data/chirps) |
| Landsat Satellite Imagery | USGS / NASA | Satellite Imagery | images_labels | [link](https://earthexplorer.usgs.gov/) |
| World Bank Climate Change Knowledge Portal | World Bank | Climate Portal | weather_profiles | [link](https://climateknowledgeportal.worldbank.org/country/myanmar) |
| World Bank Open Data - Myanmar | World Bank | Development Database | crops, locations, market_prices, weather_profiles | [link](https://data.worldbank.org/country/myanmar) |
| WMO World Weather Information Service | World Meteorological Organization | International Weather Service | weather_profiles | [link](https://worldweather.wmo.int/en/country.html?countryCode=180) |
| Agricultural Extension Work and Extension Methods in Myanmar | YAU-JICA TCP | Research Paper | farming_practices | [link](https://www.researchgate.net/publication/346714761) |
| Yangon Region Commodity Exchange | Yangon Region Chamber of Commerce and Industry | Commodity Exchange | market_prices | [link](https://www.yangoncommodityexchange.com/) |
| Yezin Agricultural University Fertilizer Research | Yezin Agricultural University | University Research | fertilizers | [link](https://www.yau.edu.mm/) |
| Yezin Agricultural University Library | Yezin Agricultural University | Academic Library | crops, diseases, farming_practices, pests, soils | [link](http://opac.yau.edu.mm/) |
| Yezin Agricultural University Research Publications | Yezin Agricultural University | Academic Repository | farming_practices | [link](https://meral.edu.mm/c/yau) |

## 5. Embedded references in records (122)

Cited inline via `references[].ref_id` in the data files.

| ref_id | Title | Tier | Cited in | Link |
|---|---|---|---|---|
| `REF-ARCC-MANGOHOPPER` | Mango Hopper: Bioecology and Management - A Review (Agricultural Reviews) | 4 | pests | [link](http://arccarticles.s3.amazonaws.com/webArticle/articles/ar281007.pdf) |
| `REF-BLIGHTSIM` | BLIGHTSIM: late blight model with temperature and humidity (PMC) | 5 | diseases | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7459445/) |
| `REF-BUGWOOD-RMAIDIS` | Rhopalosiphum maidis (corn leaf aphid) - Bugwoodwiki NPIPM | 4 | pests | [link](https://wiki.bugwood.org/NPIPM:Rhopalosiphum_maidis_(corn)) |
| `REF-CABI-ACRACCIVORA` | Aphis craccivora (groundnut aphid) - CABI Compendium | 3 | pests | [link](https://www.cabidigitallibrary.org/doi/full/10.1079/cabicompendium.6192) |
| `REF-CABI-FOC` | Fusarium oxysporum f.sp. ciceris (Fusarium wilt of chickpea) - CABI Compendium | 3 | diseases | [link](https://www.cabidigitallibrary.org/doi/abs/10.1079/cabicompendium.24627) |
| `REF-CABI-GLM-AFRICA` | Prospects for the biological control of the groundnut leaf miner, Aproaerema modicella, in Africa | 3 | pests | [link](https://www.cabidigitallibrary.org/doi/10.1079/PAVSNNR20061031) |
| `REF-CABI-NVIRESCENS` | Nephotettix virescens (green paddy leafhopper) - CABI Compendium | 3 | pests | [link](https://www.cabidigitallibrary.org/doi/10.1079/cabicompendium.36198) |
| `REF-CCAFS-CSA-MMR` | Climate-smart crops for Myanmar's dry regions (CCAFS) | 3 | farming_practices | [link](https://ccafs.cgiar.org/news/climate-smart-crops-myanmars-dry-regions) |
| `REF-CDZ-WATERBAL` | Rainfall-related opportunities, risks and constraints to rainfed cropping in the Central Dry Zone of Myanmar (Agric. Systems) | 3 | soils | [link](https://www.sciencedirect.com/science/article/abs/pii/S0308521X17310533) |
| `REF-CHICKPEA-GDD` | A growing degree day model for chickpea genotypes under temperature stress | 4 | crops | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11861096/) |
| `REF-CHILCV` | An Overview of Chili Leaf Curl Disease: Mechanisms, Impact and Management in Indian Subcontinent (PMC) | 5 | diseases | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC9277185/) |
| `REF-CHILLI-ANTH` | Chilli Anthracnose: The Epidemiology and Management (PMC) | 5 | diseases | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC5044472/) |
| `REF-CNI-SUGARCANE` | Sugarcane price rises up to 120,000 kyat per ton | 4 | market_prices | [link](https://cnimyanmar.com/index.php/english-edition/17906-sugarcane-price-rises-up-to-120-000-kyat-per-ton) |
| `REF-CORTEVA-NLB` | Northern leaf blight | Maize Disease Management - Corteva | 4 | diseases | [link](https://www.corteva.com/uk/tools-and-advice/disease-management/northern-leaf-blight.html) |
| `REF-COTTON-FAO56` | Evaluation of FAO-56 crop coefficient procedures for cotton | 4 | crops | [link](https://www.researchgate.net/publication/4876380_Evaluation_of_FAO-56_crop_coefficient_procedures_for_deficit_irrigation_management_of_cotton_in_a_humid_climate) |
| `REF-DERIVED` | Derived from pest/disease control records in this KB | 5 | pesticides |  |
| `REF-DOA-MIS-PEANUT` | Peanut prices stay high in domestic market - DoA MIS | 1 | market_prices | [link](https://www.doa.gov.mm/mis/index.php?route=cms/article&article_id=66) |
| `REF-ETURC-TEMP` | Temperature Adaptation of Exserohilum turcicum Isolates (PMC) | 5 | diseases | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC7913211/) |
| `REF-FAO-AG120-MM` | FAO - Improving plant nutrient management (Myanmar soils overview) | 3 | soils | [link](https://www.fao.org/4/ag120e/ag120e15.htm) |
| `REF-FAO-FAW-MANUAL` | FAO Manual on Integrated Fall Armyworm Management | 1 | pests | [link](https://openknowledge.fao.org/server/api/core/bitstreams/9b3b2198-00ef-4484-91e6-fc8c87a505c5/content) |
| `REF-FAO-GAP-MM` | Good Agricultural Practices (GAP) Myanmar pulses (FAO) | 3 | crops | [link](https://openknowledge.fao.org/server/api/core/bitstreams/bf36068f-5838-4614-9545-3a458f5a9b95/content) |
| `REF-FAO-GM` | FAO — green manure / soil fertility management | 3 | farming_practices | [link](https://openknowledge.fao.org/items/818ac480-b6f1-4ee1-bba5-8d794f450f52) |
| `REF-FAO-GNUT-ICM` | Handbook on integrated crop management of groundnut (FAO) | 3 | crops | [link](https://openknowledge.fao.org/server/api/core/bitstreams/a825f44a-0409-466a-94b4-135e4bc9fd27/content) |
| `REF-FAO-HWSD-PORTAL` | FAO Soils Portal - Harmonized World Soil Database v1.2 | 2 | soils | [link](https://www.fao.org/soils-portal/data-hub/soil-maps-and-databases/harmonized-world-soil-database-v12/en/) |
| `REF-FAO-INM` | FAO — integrated nutrient management | 3 | farming_practices | [link](https://openknowledge.fao.org/items/818ac480-b6f1-4ee1-bba5-8d794f450f52) |
| `REF-FAO-IPM` | FAO Manual on Integrated Fall Armyworm Management | 3 | farming_practices | [link](https://openknowledge.fao.org/server/api/core/bitstreams/9b3b2198-00ef-4484-91e6-fc8c87a505c5/content) |
| `REF-FAO-RUBBER` | Rubber tree cultivation (FAO Y0153E) | 3 | crops | [link](https://www.fao.org/4/Y0153E/Y0153E04.htm) |
| `REF-FAO-SLM` | FAO — sustainable land management on slopes | 3 | farming_practices | [link](https://www.fao.org/4/x5677e/x5677e04.htm) |
| `REF-FAO-WATER` | FAO — water and crop production | 3 | farming_practices | [link](https://www.fao.org/3/i2800e/i2800e.pdf) |
| `REF-FAO56-KC` | FAO-56 Ch.6 Table 12 Single Crop Coefficients | 3 | crops | [link](https://www.fao.org/4/x0490e/x0490e0b.htm) |
| `REF-FAO56-VEG` | Standard single & basal crop coefficients for vegetable crops (FAO56 update) | 4 | crops | [link](https://www.sciencedirect.com/science/article/abs/pii/S0378377419321201) |
| `REF-FAO56REV-TBASE` | Base and upper temperature thresholds for GDD (FAO56rev review) | 4 | crops | [link](https://www.sciencedirect.com/science/article/pii/S037837742500469X) |
| `REF-FOC-EPI` | The Epidemiology of Fusarium Wilt of Banana - Frontiers in Plant Science | 5 | diseases | [link](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2019.01395/full) |
| `REF-GNLM-COFFEE` | Myanmar coffee beans fetch $5,000 per tonne | 4 | market_prices | [link](https://www.gnlm.com.mm/myanmar-coffee-beans-fetch-5000-per-tonne/) |
| `REF-GNLM-RUBBER` | Myanmar natural rubber price soar to nearly K1,000 per pound on weak global trend | 4 | market_prices | [link](https://www.gnlm.com.mm/myanmar-natural-rubber-price-soar-to-nearly-k1000-per-pound-on-weak-global-trend/) |
| `REF-GNUT-TIKKA` | Management of Cercospora Leaf Spot of Groundnut through Systemic Fungicides | 5 | diseases | [link](https://www.researchgate.net/publication/308076754_Management_of_Cercospora_Leaf_Spot_of_Groundnut_Cercospora_Arachidicola_Cercosporidium_Personatum_Through_the_use_of_Systemic_Fungicides) |
| `REF-HLB-ECOL` | Ecological Aspects of Citrus Greening (HLB): Asian Citrus Psyllid (PMC) | 5 | diseases | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC6681385/) |
| `REF-HLB-MGMT` | Huanglongbing Pandemic: Current Challenges and Emerging Management Strategies (PMC) | 5 | diseases | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9824665/) |
| `REF-HWSD-V2` | Harmonized World Soil Database version 2.0 (FAO/IIASA) | 2 | soils | [link](https://openknowledge.fao.org/server/api/core/bitstreams/149f1562-bf6a-439f-9d3a-eb93940f39cf/content) |
| `REF-ICAR-PIGEONPEA-ETL` | Yield loss and economic threshold estimates for pod borer in late maturing pigeonpea | 4 | pests | [link](https://epubs.icar.org.in/index.php/IJAgS/article/view/144559) |
| `REF-ICAR-SESAME-GALLFLY` | Identification of resistant sources for gall fly, Asphondylia sesami in sesame | 4 | pests | [link](https://epubs.icar.org.in/index.php/JOR/article/view/144362) |
| `REF-IFDC-SOIL-2018` | A Soil Fertility and Fertilizer Management Strategy for Myanmar (IFDC, 2018) | 2 | soils | [link](https://ifdc.org/wp-content/uploads/2018/11/A-Soil-Fertility-and-Fertilizer-Management-Strategy-for-Myanmar-11-16-2018.pdf) |
| `REF-IIHR-MANGOHOPPER` | Biological control of Mango inflorescence hoppers Idioscopus spp - ICAR-IIHR | 3 | pests | [link](https://iihr.res.in/biological-control-mango-inflorescence-hoppers-idioscopus-spp) |
| `REF-INTAGRI-MM-SOIL` | On the Classification Characteristics of Soils in Myanmar (Int. J. Agricultural Technology) | 3 | soils | [link](http://www.intagrijournal.org/journal/article.php?code=88425) |
| `REF-INTECH-CHILLITHRIPS` | An Overview of Chilli Thrips, Scirtothrips dorsalis: Biology, Distribution and Management | 3 | pests | [link](https://www.intechopen.com/chapters/41959) |
| `REF-IRAC-BTABACI` | IRAC IPM for Control of Bemisia tabaci v1.0 | 3 | pests | [link](https://irac-online.org/documents/ipm-for-control-of-bemisia-tabaci/) |
| `REF-IRRI-AWD` | Saving Water with Alternate Wetting Drying (AWD) — IRRI Rice Knowledge Bank | 3 | farming_practices | [link](http://www.knowledgebank.irri.org/training/fact-sheets/water-management/saving-water-alternate-wetting-drying-awd) |
| `REF-IRRI-BLAST` | Blast (leaf and collar) - IRRI Rice Knowledge Bank | 3 | diseases | [link](http://www.knowledgebank.irri.org/training/fact-sheets/pest-management/diseases/item/blast-leaf-collar) |
| `REF-IRRI-BLB` | Bacterial blight - IRRI Rice Knowledge Bank | 3 | diseases | [link](http://www.knowledgebank.irri.org/decision-tools/rice-doctor/rice-doctor-fact-sheets/item/bacterial-blight) |
| `REF-IRRI-BPH` | Planthopper - IRRI Rice Knowledge Bank | 3 | pests | [link](http://www.knowledgebank.irri.org/training/fact-sheets/pest-management/insects/item/planthopper) |
| `REF-IRRI-GALLMIDGE` | Rice gall midge - IRRI Rice Knowledge Bank | 3 | pests | [link](http://www.knowledgebank.irri.org/training/fact-sheets/pest-management/insects/item/rice-gall-midge) |
| `REF-IRRI-GHG-AWD` | GHG Mitigation in Rice — Alternate Wetting and Drying | 3 | farming_practices | [link](https://ghgmitigation.irri.org/mitigation-technologies/alternate-wetting-and-drying) |
| `REF-IRRI-MM-SALT` | Myanmar partners produce salinity-tolerant rice varieties (Rice Today, IRRI) | 3 | crops | [link](https://ricetoday.irri.org/myanmar-partners-produce-high-yielding-salinity-tolerant-rice-varieties/) |
| `REF-IRRI-SHB` | Sheath blight - IRRI Rice Knowledge Bank | 3 | diseases | [link](http://www.knowledgebank.irri.org/training/fact-sheets/pest-management/diseases/item/sheath-blight) |
| `REF-IRRI-TUNGRO` | Tungro - IRRI Rice Knowledge Bank | 3 | diseases | [link](http://www.knowledgebank.irri.org/training/fact-sheets/pest-management/diseases/item/tungro) |
| `REF-IRRI-ZN` | IRRI Rice Knowledge Bank - Zinc deficiency | 3 | soils | [link](http://www.knowledgebank.irri.org/training/fact-sheets/nutrient-management/deficiencies-and-toxicities-fact-sheet/item/zinc-deficiency) |
| `REF-JABB-BPH-REVIEW` | A Review on Brown Planthopper (Nilaparvata lugens Stal), a Major Pest of Rice in Asia and Pacific | 4 | pests | [link](https://journalajrcs.com/index.php/AJRCS/article/view/104) |
| `REF-JABB-SESAME-PESTS` | Introduction to Insect Pests of Sesame (Sesamum indicum L.) and Their Management | 4 | pests | [link](https://sdiopr.s3.ap-south-1.amazonaws.com/2025/JANUARY/11_Jan_2025/JABB_128327/Rev_JABB_128327_Kan_A.pdf) |
| `REF-LUCID-BPH-064` | Rice brown planthopper (064) - Pacific Pests fact sheet | 3 | pests | [link](https://apps.lucidcentral.org/pppw_v10/text/web_full/entities/rice_brown_planthopper_064.htm) |
| `REF-LUCID-YSB-533` | Rice yellow stem borer (533) - Pacific Pests fact sheet | 3 | pests | [link](https://apps.lucidcentral.org/pppw_v11/pdf/web_full/rice_yellow_stem_borer_533.pdf) |
| `REF-MAIZE-NPK` | Estimating maize nutrient uptake requirements | 4 | crops | [link](https://www.researchgate.net/publication/223837442_Estimating_maize_nutrient_uptake_requirements) |
| `REF-MANGO-ANTH` | Mango anthracnose disease: current situation and future research - Frontiers | 5 | diseases | [link](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2023.1168203/full) |
| `REF-MDN-ONION` | Onion prices rally to K2,000 per viss in Mandalay market | 4 | market_prices | [link](https://mdn.gov.mm/en/onion-prices-rally-k2000-viss-mandalay-market) |
| `REF-MDPI-BTABACI` | A Review of the Biology and Control of Whitefly, Bemisia tabaci | 3 | pests | [link](https://www.mdpi.com/2075-4450/11/9/619) |
| `REF-MM-CHICKPEA` | Development and adoption of improved chickpea varieties in Myanmar | 4 | crops | [link](https://www.researchgate.net/publication/228521730_Development_and_adoption_of_improved_chickpea_varieties_in_Myanmar) |
| `REF-MM-MANGROVE` | Myanmar Coast mangroves (coastal saline ecology) | 4 | soils | [link](https://en.wikipedia.org/wiki/Myanmar_Coast_mangroves) |
| `REF-MM-MUNG-EFF` | Technical Efficiency of Mung Bean Producers: The Case of Myanmar | 4 | crops | [link](https://www.researchgate.net/publication/356953660_Technical_Efficiency_of_Mung_Bean_Producers_The_Case_of_Myanmar) |
| `REF-MM-PHYLLODY` | Phyllody Phytoplasma infecting Sesame (Sesamum indicum) in Myanmar | 5 | diseases | [link](https://www.researchgate.net/publication/262552063_Phyllody_Phytoplasma_infecting_Sesame_Sesamum_indicum_in_Myanmar) |
| `REF-MM-SEED-SESAME` | Myanmar Seed Information Portal - Sesame protocol | 1 | crops | [link](http://www.myanmarseedportal.gov.mm/en/protocol/sesame) |
| `REF-MM-XOO` | Marker-assisted enhancement of bacterial blight resistance (PMC) | 5 | diseases | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC10561094/) |
| `REF-NASA-POWER` | NASA POWER climatology point Yangon (16.8667,96.1833) | 3 | weather_profiles | [link](https://power.larc.nasa.gov/) |
| `REF-NCBI-CALLOSOBRUCHUS` | Management of stored grain pest with special reference to Callosobruchus maculatus: A review | 3 | pests | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8749198/) |
| `REF-NCBI-CHILLITHRIPS-FUNGI` | Control Efficacy of Entomopathogenic Fungus against Chili Thrips on Chili Plant | 3 | pests | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9409067/) |
| `REF-NCBI-ME-RESPONSE` | Monitoring the Methyl Eugenol Response and Non-Responsiveness Mechanisms in Oriental Fruit Fly | 3 | pests | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9695349/) |
| `REF-NCBI-RMAIDIS-DEFENSE` | Transcriptomic and volatile signatures associated with maize defense against corn leaf aphid | 3 | pests | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7968207/) |
| `REF-OPENCODE` | open_code Myanmar agri datasets (peer dataset) | 5 | crop_calendar, crops, diseases, farming_practices, fertilizers, images_labels, irrigation, market_prices, pesticides, pests, soils, weather_profiles |  |
| `REF-OUP-ONIONTHRIPS` | Onion Thrips Biology, Ecology, and Management in Onion Production Systems | 3 | pests | [link](https://academic.oup.com/jipm/article/6/1/6/2936974) |
| `REF-OUP-SPIDERMITE-COTTON` | Spider Mite Infestation Rate and Initiation: Effect on Cotton Yield | 3 | pests | [link](https://academic.oup.com/jee/article-abstract/84/2/593/803016) |
| `REF-PHYLLODY-REV` | Comprehensive review on sesame phyllody, vectors and management - Plant Science Today | 5 | diseases | [link](https://horizonepublishing.com/journals/index.php/PST/article/view/9473) |
| `REF-PLANTIX-GALLMIDGE` | Asian Rice Gall Midge - Plantix Pests & Diseases | 4 | pests | [link](https://plantix.net/en/library/plant-diseases/600107/asian-rice-gall-midge/) |
| `REF-PLANTWISE-CUTWORM` | Agrotis ipsilon (black cutworm) - Plantwise Knowledge Bank | 3 | pests | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.species.3801) |
| `REF-PLANTWISE-GLM` | Groundnut Leaf Miner: Aproaerema modicella - Plantwise Knowledge Bank | 3 | pests | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.20147801428) |
| `REF-PLANTWISE-YSB` | Rice Stem Borer: Scirpophaga incertulas - Plantwise Knowledge Bank | 3 | pests | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.20157800028) |
| `REF-POPA` | Mount Popa (dormant volcano, central Myanmar; rich volcanic soils) | 4 | soils | [link](https://en.wikipedia.org/wiki/Mount_Popa) |
| `REF-PPD` | Plant Protection Division pesticide registry (Myanmar) | 1 | pesticides | [link](https://ppd.doa.gov.mm/index.php/licenselist) |
| `REF-PSU-CUTWORM` | Black Cutworm - Penn State Extension | 3 | pests | [link](https://extension.psu.edu/black-cutworm) |
| `REF-PWKB-BROWNSPOT` | Brown spot on rice: Bipolaris oryzae - Plantwise Plus Knowledge Bank | 3 | diseases | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.20167800102) |
| `REF-PWKB-DM` | Peronosclerospora sorghi (sorghum downy mildew) - Plantwise Plus Knowledge Bank | 3 | diseases | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.species.44643) |
| `REF-PWKB-FOC` | Fusarium oxysporum f.sp. cubense (Panama disease) - Plantwise Plus Knowledge Bank | 3 | diseases | [link](https://plantwiseplusknowledgebank.org/doi/full/10.1079/pwkb.species.24621) |
| `REF-QWEN-V10` | Myanmar Agri Dataset v10 (compiled DoA/FAO/MIMU) | 5 | crop_calendar, crops, diseases, fertilizers, irrigation, locations, market_prices, pests, weather_profiles |  |
| `REF-RELIEFWEB-FAW-MM` | First Detection Report of Fall Armyworm Spodoptera frugiperda on Maize in Myanmar | 2 | pests | [link](https://reliefweb.int/report/myanmar/first-detection-report-fall-armyworm-spodoptera-frugiperda-lepidoptra-noctuidae-maize) |
| `REF-RUBBER-MET` | Yield and meteorological parameters of Hevea brasiliensis | 4 | crops | [link](https://www.sciencedirect.com/science/article/abs/pii/S0168192398000513) |
| `REF-SD-CCHINENSIS-BIO` | Callosobruchus chinensis: Biology, life table parameters, host preferences and green gram resistance | 3 | pests | [link](https://www.sciencedirect.com/science/article/abs/pii/S0022474X2100151X) |
| `REF-SD-FAW-THRESH` | Global crop impacts, yield losses and action thresholds for fall armyworm: a review | 3 | pests | [link](https://www.sciencedirect.com/science/article/abs/pii/S0261219421001113) |
| `REF-SD-FRUITFLY-BD` | Comparison of biorational management approaches against mango fruit fly (Bactrocera dorsalis) in Bangladesh | 3 | pests | [link](https://www.sciencedirect.com/science/article/abs/pii/S0261219419301413) |
| `REF-SD-LEAFFOLDER` | Sustainable Management Strategies for Rice Leaffolder, Cnaphalocrocis medinalis: Progress and Prospects | 3 | pests | [link](https://www.sciencedirect.com/science/article/pii/S1672630825000149) |
| `REF-SD-SPIDERMITE-TOMATO` | Effect of Tetranychus urticae on yield, quality, and economics of tomato production | 3 | pests | [link](https://www.sciencedirect.com/science/article/abs/pii/S0261219413001336) |
| `REF-SELINA-RICE` | Rice Price in Myanmar - Market Prices | 4 | market_prices | [link](https://www.selinawamucii.com/insights/prices/myanmar/rice/) |
| `REF-SELINA-SESAME` | Sesame Seeds Price in Myanmar - Market Prices | 4 | market_prices | [link](https://www.selinawamucii.com/insights/prices/myanmar/sesame-seeds/) |
| `REF-SELINA-VEG` | Vegetables Price in Myanmar - Market Prices | 4 | market_prices | [link](https://www.selinawamucii.com/insights/prices/myanmar/vegetables/) |
| `REF-SESAME-CR` | Management of Sesame Charcoal Rot caused by Macrophomina phaseolina | 5 | diseases | [link](https://www.researchgate.net/publication/275335333_Management_of_Sesame_Sesamum_indicum_L_Charcoal_Rot_Caused_by_Macrophomina_phaseolina_Tassi_Goid_through_the_Application_of_Different_Control_Measure) |
| `REF-SHAN-FERTILITY` | Developing sustainable soil fertility in southern Shan State of Myanmar (PhD thesis) | 3 | soils | [link](https://www.academia.edu/83197478/Developing_sustainable_soil_fertility_in_southern_Shan_State_of_Myanmar) |
| `REF-SPGLOBAL-RICE-2024` | Myanmar 5% broken rice price falls to lowest in 21 months | 2 | market_prices | [link](https://www.spglobal.com/commodity-insights/en/news-research/latest-news/agriculture/112024-myanmar-5-broken-rice-price-falls-to-lowest-in-21-months) |
| `REF-SPRINGER-CHICKPEA-PODBORER` | Sustainable management of chickpea pod borer. A review | 3 | pests | [link](https://link.springer.com/article/10.1007/s13593-017-0428-8) |
| `REF-SPRINGER-COWPEAAPHID` | Control of the cowpea aphid, Aphis craccivora, in cowpea | 4 | pests | [link](https://link.springer.com/article/10.1023/A:1018461320137) |
| `REF-SPRINGER-ETL-RICE` | Economic Thresholds and Injury Levels for Insect Pests of Rice | 4 | pests | [link](https://link.springer.com/chapter/10.1007/978-1-4612-3124-0_2) |
| `REF-SPRINGER-THRIPS-ETL` | Impact and Economic Threshold of Thrips tabaci on Onions | 4 | pests | [link](https://link.springer.com/chapter/10.1007/978-1-4899-1409-5_6) |
| `REF-SPRINGER-YSB-NEPAL` | Safeguarding rice crops in Nepal: strategies against the yellow stem borer | 4 | pests | [link](https://link.springer.com/article/10.1007/s44279-024-00065-8) |
| `REF-SREP-TUNGRO-IPM` | An integrated mathematical model for optimizing IPM strategies against rice tungro virus disease | 3 | pests | [link](https://www.nature.com/articles/s41598-025-22236-3) |
| `REF-SRI-MMR` | Myanmar — The System of Rice Intensification (SRI-Rice, Cornell) | 3 | farming_practices | [link](https://sri.ciifad.cornell.edu/countries/myanmar/index.html) |
| `REF-STUB` | auto-created placeholder node | 6 | crops, locations |  |
| `REF-TRICY-EFF` | Efficacy of tricyclazole 75% WP on paddy blast | 5 | diseases | [link](https://www.agronomyjournals.com/archives/2025/vol8issue11/PartD/8-10-151-582.pdf) |
| `REF-TRIDGE-PEANUTOIL` | Myanmar Peanut Oil market overview | 4 | market_prices | [link](https://www.tridge.com/intelligences/peanut-oil/MM) |
| `REF-TRIDGE-SESAME` | Myanmar Sesame Seed market overview | 4 | market_prices | [link](https://www.tridge.com/intelligences/sesame-seed/MM) |
| `REF-UCIPM-LB` | Late Blight / Potato - UC IPM Pest Management Guidelines | 4 | diseases | [link](https://ipm.ucanr.edu/agriculture/potato/late-blight/) |
| `REF-UCIPM-PM` | Powdery Mildew on Vegetables - UC IPM | 4 | diseases | [link](https://ipm.ucanr.edu/home-and-landscape/powdery-mildew-on-vegetables/) |
| `REF-UMN-EB` | Early blight in tomato and potato - UMN Extension | 4 | diseases | [link](https://extension.umn.edu/disease-management/early-blight-tomato-and-potato) |
| `REF-USDA-GAIN-BM2025` | USDA FAS Grain and Feed Annual - Burma 2025 (BM2025-0004) | 2 | market_prices | [link](https://apps.fas.usda.gov/newgainapi/api/Report/DownloadReportByFileName?fileName=Grain+and+Feed+Annual_Rangoon_Burma+-+Union+of_BM2025-0004.pdf) |
| `REF-VALID-SHB` | Management of sheath blight in rice through Validamycin, Trichoderma and Pseudomonas | 5 | diseases | [link](https://www.researchgate.net/publication/324176229_Management_of_sheath_blight_in_rice_through_application_of_Validamycin_Trichoderma_harzianum_and_Pseudomonas_fluorescence) |
| `REF-VIKAS-PP` | Pigeon pea package of practices (Vikaspedia) | 4 | crops | [link](https://en.vikaspedia.in/viewcontent/agriculture/crop-production/package-of-practices/pulses/pigeon-pea?lgn=en) |
| `REF-WFP-MMR-AUG2025` | Myanmar Monthly Food Price Report - August 2025 (Htar, Minten, Masias) | 1 | market_prices | [link](https://cgspace.cgiar.org/server/api/core/bitstreams/f8a02a6c-ca77-44c7-b9bc-99217c34f255/content) |
| `REF-WRB-NITISOL` | Nitisol (World Reference Base reference soil group) | 4 | soils | [link](https://en.wikipedia.org/wiki/Nitisol) |

> Tier: 1=official/govt · 2=intl database · 3=research/extension · 4=reference/encyclopedic
