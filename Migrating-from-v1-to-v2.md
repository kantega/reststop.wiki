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


## Migrate Plugin using DefaultJaxRsPlugin

V1 API:

    public class RestPlugin extends DefaultJaxRsPlugin {
    
        public RestPlugin(BlogDao blogDao, BlogPostDao blogPostDao, BlogPostCommentDao blogPostCommentDao, 
             MetricRegistry metricRegistry) {
            addJaxRsSingletonResource(new BlogsResource(blogDao, blogPostDao, blogPostCommentDao, metricRegistry));
        }
    }

V2 API:

    @Plugin
    public class RestPlugin  {

        @Export
        private final Application metricsApp;

        public RestPlugin(BlogDao blogDao, BlogPostDao blogPostDao, BlogPostCommentDao blogPostCommentDao, 
                 MetricRegistry metricRegistry, ApplicationBuilder applicationBuilder) {

            metricsApp = applicationBuilder.application()
                    .singleton(new BlogsResource(blogDao, blogPostDao, blogPostCommentDao, metricRegistry))
                    .build();
        }
    }

