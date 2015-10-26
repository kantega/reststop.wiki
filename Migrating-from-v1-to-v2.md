Example plugin using V2 API

    @Plugin
    public class HelloworldJaxRsPlugin  {
    
         @Export
         private final Application helloApp;

         public HelloworldJaxRsPlugin(@Config String configParam,
                 ApplicationBuilder applicationBuilder) {

                 helloApp = applicationBuilder.application()
                    .singleton(new HelloWorldRootResource())
                    .singleton(new HelloworldResource())
                    .resource(ValidationMessageFeature.class)
                    .build();
        }
    }