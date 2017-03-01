Welcome to the ecs-zimbra-store-manager wiki!

## Plugin configuration parameters.

You configure the zimbra store manager plugin by modifying `ecs.properties` in your zimbra plugin, following instructions in https://github.com/EMCECS/ecs-zimbra-store-manager. Here are the configuration lines for the plugin.

    ## Unique name of the Zimbra store, Used to prevent name clashes while creating buckets.
    ## You may wish to use the unique name of the Zimbra server where this extension is installed.
    zimbra.store_name=store1
    ## Scheme for mailbox storage locations. Possible values are Bucket or Prefix
    zimbra.mailbox_locator_scheme=Prefix
    ## Number of delete threads to use (to make deletions faster)
    zimbra.number_of_delete_threads=25
    # ECS Config URI - specify all client properties at once
    ecs.s3_config_uri
    ## Legacy parameter properties
    ## ECS Access Key
    ecs.access_key=
    ## ECS Secret Key
    ecs.secret_key=
    ## ECS endpoints list, delimited with ','
    ## If the smart client is not used, then only first endpoint is used
    ecs.endpoints=https://object.ecstestdrive.com:443
    ## Use ECS S3 Smart Client with load balancing feature
    ecs.use_smart_client=false
    ## Set the protocol that will be used for connections (HTTP or HTTPS)
    ecs.client_protocol=https

You always need to specify a unique store name for creating your zimbra data buckets, and you may wish to change the mailbox locator scheme - either one bucket per mailbox, or one prefix per mailbox in a single bucket. You specify the remaining client configuration parameters by setting either the config uri property, or the remaining 5 properties. Information on these parameters may be found at the URL below, except for `endpoints`, which is a comma-delimited list of base S3 URLs, e.g., `https://my-s3-server.my_company.com:1066/root_context/`.

https://github.com/EMCECS/ecs-object-client-java/wiki/Config-URI-format