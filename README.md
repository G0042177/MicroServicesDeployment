# MicroServicesDeployment
Catalog service
<img width="1519" height="829" alt="image" src="https://github.com/user-attachments/assets/d8679222-35fb-499c-95be-930c6988f057" />
Order service
<img width="1525" height="743" alt="image" src="https://github.com/user-attachments/assets/b87cbed0-75eb-4d5f-bebf-a9b14e999e15" />
Docker images
<img width="1262" height="624" alt="image" src="https://github.com/user-attachments/assets/d0c10e81-6ea8-44e6-b037-82cb87670fea" />
Docker containers
<img width="948" height="201" alt="image" src="https://github.com/user-attachments/assets/c237840a-7e9d-4544-b3e7-acd566e9e94b" />

<img width="1431" height="898" alt="image" src="https://github.com/user-attachments/assets/4db570d4-db74-4c32-802b-d29eba4050e6" />
<img width="1414" height="756" alt="image" src="https://github.com/user-attachments/assets/3bbdf390-ab84-403d-ab06-269e2fed0b73" />

• Why does the workflow run Maven before building the Docker image? 
it builds jar that gets copied into the image
• Why can the deployment repository run the application without source code? 
compose files pulls the built images from the GHCR, the code is inside the images
• Why does Order use catalog rather than localhost? 
