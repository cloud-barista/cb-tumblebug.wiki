# How to use

- Create a MCIS consists of one VM (using any method)
  - Host requirement: https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-requirements (suggest 4 vCPU / 8GB Mem)
  - OS requirement : Ubuntu 22.04 (verified to run this script)
- Assign DNS record to the public IP of the VM of the MCIS (this script uses Route53 of AWS. Users can use own DNS)
  - cb-tumblebug/src/testclient/scripts/sequentialFullTest/update-dns-for-mcis-ip.sh -n [MCIS-ID] -x [your-Route53-domain-id] -y [your-domainName-for-service]
  - ex: ./update-dns-for-mcis-ip.sh -n **mc **-x **/hostedzone/Z066922344BWOY9B7T** -y **my.cloud.org**
- Assign DNS record to the public IP of the VM of the MCIS
  - cb-tumblebug/src/testclient/scripts/sequentialFullTest/deploy-jitsi-to-mcis.sh -n [MCIS-ID] -x [your-email-for-certificate] -y [your-domainName-for-service]
  - ex: ./deploy-jitsi-to-mcis.sh -n mc -x my@email.re.kr -y my.cloud.org


