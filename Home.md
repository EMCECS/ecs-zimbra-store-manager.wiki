Welcome to the ecs-zimbra-store-manager wiki!

## Configuring the plugin

You configure the zimbra store manager plugin by adding lines to `alfresco-global.properties` in your alfresco installation. Here are the configuration lines for the plugin.

    #where to store the data
    ecss3.bucketName=
    #configuration parameters for the ecs client
    ecss3.config_uri=
    #configuration parameters for the ecs client - legacy version
    ecss3.endpoint=
    ecss3.access_key=
    ecss3.secret_key=
    ecss3.enable_vhost=
    ecss3.smart_client=

You always need to specify a unique bucket name for storing your zimbra data. You specify most of the remaining client configuration parameters by setting either the config uri property, or the remaining 5 properties. Information on these parameters may be found at the URL below, except for `endpoint`, which is the base S3 URL, e.g., `https://my-s3-server.my_company.com:1066/root_context/`.

https://github.com/EMCECS/ecs-object-client-java/wiki/Config-URI-format