Please refer to https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go

	g := e.Group("/tumblebug/ns", common.NsValidation())

	g.POST("", common.RestPostNs)
	g.GET("/:nsId", common.RestGetNs)
	g.GET("", common.RestGetAllNs)
	g.PUT("/:nsId", common.RestPutNs)
	g.DELETE("/:nsId", common.RestDelNs)
	g.DELETE("", common.RestDelAllNs)

	g.POST("/:nsId/mcis", mcis.RestPostMcis)
	g.GET("/:nsId/mcis/:mcisId", mcis.RestGetMcis)
	g.GET("/:nsId/mcis", mcis.RestGetAllMcis)
	g.PUT("/:nsId/mcis/:mcisId", mcis.RestPutMcis)
	g.DELETE("/:nsId/mcis/:mcisId", mcis.RestDelMcis)
	g.DELETE("/:nsId/mcis", mcis.RestDelAllMcis)

	g.POST("/:nsId/mcis/:mcisId/vm", mcis.RestPostMcisVm)
	g.GET("/:nsId/mcis/:mcisId/vm/:vmId", mcis.RestGetMcisVm)
	//g.GET("/:nsId/mcis", mcis.RestGetAllMcis)
	//g.PUT("/:nsId/mcis/:mcisId", mcis.RestPutMcis)
	g.DELETE("/:nsId/mcis/:mcisId/vm/:vmId", mcis.RestDelMcisVm)
	//g.DELETE("/:nsId/mcis", mcis.RestDelAllMcis)

	g.POST("/:nsId/mcis/recommend", mcis.RestPostMcisRecommand)

	g.POST("/:nsId/resources/image", mcir.RestPostImage)
	g.GET("/:nsId/resources/image/:imageId", mcir.RestGetImage)
	g.GET("/:nsId/resources/image", mcir.RestGetAllImage)
	g.PUT("/:nsId/resources/image/:imageId", mcir.RestPutImage)
	g.DELETE("/:nsId/resources/image/:imageId", mcir.RestDelImage)
	g.DELETE("/:nsId/resources/image", mcir.RestDelAllImage)

	g.POST("/:nsId/resources/sshKey", mcir.RestPostSshKey)
	g.GET("/:nsId/resources/sshKey/:sshKeyId", mcir.RestGetSshKey)
	g.GET("/:nsId/resources/sshKey", mcir.RestGetAllSshKey)
	g.PUT("/:nsId/resources/sshKey/:sshKeyId", mcir.RestPutSshKey)
	g.DELETE("/:nsId/resources/sshKey/:sshKeyId", mcir.RestDelSshKey)
	g.DELETE("/:nsId/resources/sshKey", mcir.RestDelAllSshKey)

	g.POST("/:nsId/resources/spec", mcir.RestPostSpec)
	g.GET("/:nsId/resources/spec/:specId", mcir.RestGetSpec)
	g.GET("/:nsId/resources/spec", mcir.RestGetAllSpec)
	g.PUT("/:nsId/resources/spec/:specId", mcir.RestPutSpec)
	g.DELETE("/:nsId/resources/spec/:specId", mcir.RestDelSpec)
	g.DELETE("/:nsId/resources/spec", mcir.RestDelAllSpec)

	g.POST("/:nsId/resources/fetchSpecs", mcir.RestFetchSpecs)

	g.POST("/:nsId/resources/securityGroup", mcir.RestPostSecurityGroup)
	g.GET("/:nsId/resources/securityGroup/:securityGroupId", mcir.RestGetSecurityGroup)
	g.GET("/:nsId/resources/securityGroup", mcir.RestGetAllSecurityGroup)
	g.PUT("/:nsId/resources/securityGroup/:securityGroupId", mcir.RestPutSecurityGroup)
	g.DELETE("/:nsId/resources/securityGroup/:securityGroupId", mcir.RestDelSecurityGroup)
	g.DELETE("/:nsId/resources/securityGroup", mcir.RestDelAllSecurityGroup)

	g.POST("/:nsId/resources/vNet", mcir.RestPostVNet)
	g.GET("/:nsId/resources/vNet/:vNetId", mcir.RestGetVNet)
	g.GET("/:nsId/resources/vNet", mcir.RestGetAllVNet)
	g.PUT("/:nsId/resources/vNet/:vNetId", mcir.RestPutVNet)
	g.DELETE("/:nsId/resources/vNet/:vNetId", mcir.RestDelVNet)
	g.DELETE("/:nsId/resources/vNet", mcir.RestDelAllVNet)

	/*
		g.POST("/:nsId/resources/subnet", mcir.RestPostSubnet)
		g.GET("/:nsId/resources/subnet/:subnetId", mcir.RestGetSubnet)
		g.GET("/:nsId/resources/subnet", mcir.RestGetAllSubnet)
		g.PUT("/:nsId/resources/subnet/:subnetId", mcir.RestPutSubnet)
		g.DELETE("/:nsId/resources/subnet/:subnetId", mcir.RestDelSubnet)
		g.DELETE("/:nsId/resources/subnet", mcir.RestDelAllSubnet)
		g.POST("/:nsId/resources/publicIp", mcir.RestPostPublicIp)
		g.GET("/:nsId/resources/publicIp/:publicIpId", mcir.RestGetPublicIp)
		g.GET("/:nsId/resources/publicIp", mcir.RestGetAllPublicIp)
		g.PUT("/:nsId/resources/publicIp/:publicIpId", mcir.RestPutPublicIp)
		g.DELETE("/:nsId/resources/publicIp/:publicIpId", mcir.RestDelPublicIp)
		g.DELETE("/:nsId/resources/publicIp", mcir.RestDelAllPublicIp)
		g.POST("/:nsId/resources/vNic", mcir.RestPostVNic)
		g.GET("/:nsId/resources/vNic/:vNicId", mcir.RestGetVNic)
		g.GET("/:nsId/resources/vNic", mcir.RestGetAllVNic)
		g.PUT("/:nsId/resources/vNic/:vNicId", mcir.RestPutVNic)
		g.DELETE("/:nsId/resources/vNic/:vNicId", mcir.RestDelVNic)
		g.DELETE("/:nsId/resources/vNic", mcir.RestDelAllVNic)
	*/

	// We cannot use these wildcard method below.
	// https://github.com/labstack/echo/issues/382
	//g.DELETE("/:nsId/resources/:resourceType/:resourceId", mcir.RestDelResource)
	//g.DELETE("/:nsId/resources/:resourceType", mcir.RestDelAllResources)

	g.GET("/:nsId/checkResource/:resourceType/:resourceId", mcir.RestCheckResource)
	g.GET("/:nsId/checkMcis/:mcisId", mcis.RestCheckMcis)
	g.GET("/:nsId/mcis/:mcisId/checkVm/:vmId", mcis.RestCheckVm)

	e.GET("/tumblebug/checkNs/:nsId", common.RestCheckNs)

	e.GET("/tumblebug/connConfig", common.RestGetConnConfigList)
	e.GET("/tumblebug/connConfig/:connConfigName", common.RestGetConnConfig)
	e.GET("/tumblebug/region", common.RestGetRegionList)
	e.GET("/tumblebug/region/:regionName", common.RestGetRegion)

	e.GET("/tumblebug/lookupSpec", mcir.RestLookupSpecList)
	e.GET("/tumblebug/lookupSpec/:specName", mcir.RestLookupSpec)