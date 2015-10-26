Plugin using V2 API

    import org.kantega.reststop.api.Export;
    import org.kantega.reststop.api.Plugin;
    import org.kantega.reststop.jaxrsapi.ApplicationBuilder;
    import javax.ws.rs.core.Application;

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