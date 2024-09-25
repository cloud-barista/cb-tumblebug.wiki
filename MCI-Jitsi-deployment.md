# How to use

- Create a MCIS consists of one VM (using any method)
  - Host requirement: https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-requirements (suggest 4 vCPU / 8GB Mem)
  - OS requirement : Ubuntu 22.04 (verified to run this script)

    ![image](https://user-images.githubusercontent.com/5966944/212041122-088e4e1f-d017-4af1-a71d-5fc9fa5f5eba.png)

    ![image](https://user-images.githubusercontent.com/5966944/212041423-4f340e5d-748c-4676-9675-979a2298b598.png)


- Assign DNS record to the public IP of the VM of the MCIS (this script uses Route53 of AWS. Users can use own DNS)
  - cb-tumblebug/src/testclient/scripts/sequentialFullTest/update-dns-for-mcis-ip.sh -n [MCIS-ID] -x [your-Route53-domain-id] -y [your-domainName-for-service]
  - ex: ./update-dns-for-mcis-ip.sh -n **mc **-x **/hostedzone/Z066922344BWOY9B7T** -y **my.cloud.org**
  - Note: Cloud-Barista does not provide DNS service, users need to handle DNS. This script is a tool for testing video conference scenario with limited support and stability.
    ![image](https://user-images.githubusercontent.com/5966944/212042533-38a67d37-be91-4223-99bd-6f84dc1d0f5e.png)
    ![image](https://user-images.githubusercontent.com/5966944/212042723-e35c4aab-3689-48a5-baf1-4bbba978066e.png)


- Assign DNS record to the public IP of the VM of the MCIS
  - cb-tumblebug/src/testclient/scripts/sequentialFullTest/deploy-jitsi-to-mcis.sh -n [MCIS-ID] -x [your-email-for-certificate] -y [your-domainName-for-service]
  - ex: ./deploy-jitsi-to-mcis.sh -n mc -x my@email.re.kr -y my.cloud.org
    ![image](https://user-images.githubusercontent.com/5966944/212043327-e7c5cf31-7460-4bad-a0d2-f247d804a684.png)
    ![image](https://user-images.githubusercontent.com/5966944/212043688-12b3a5d4-5be4-4cf0-bac7-87e5c4ad21f9.png)

- Access to the live Jitsi server using the DNS
  - Use any Web browser (allow camera and mic)
    ![image](https://user-images.githubusercontent.com/5966944/212044085-0f5b6e73-138a-47e0-b6bd-36f0612e8a59.png)
  - `Start meeting` will create a new conference room
    ![image](https://user-images.githubusercontent.com/5966944/212045066-e1e18c82-5d13-438c-9e49-23b9654b6bbe.png)
  - The URL can be shared to invite your friends
    ![image](https://user-images.githubusercontent.com/5966944/212045772-271a65c0-cf01-4adf-8ccf-84f259d9573f.png)




