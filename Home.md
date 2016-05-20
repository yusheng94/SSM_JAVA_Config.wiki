#### Welcome to the SSM_JAVA_Config wiki!

1. 容器启动时会自动扫描ServletContainerInitializer

2. ServletContainerInitializer负责加载相关配置，
> 调用自身的onStartup()方法,其参数Set < Class<?>> c，可通过在实现类上声明注解javax.servlet.annotation.HandlesTypes(xxx.class)，注解自动注入,
> 
> @HandlesTypes会自动扫描项目中所有的xxx.class的实现类，并将其全部注入Set

3. SpringServletContainerInitializer就是ServletContainerInitializer的实现类，
    ```
    @HandlesTypes(WebApplicationInitializer.class) 
    public class SpringServletContainerInitializer implements ServletContainerInitializer {
	    @Override  
	    public void onStartup(Set<Class<?>> webAppInitializerClasses, ServletContext servletContext) 
	    {}
    }
    ```
    从该实现类看出要传入WebApplicationInitializer参数，凡是实现了这个接口的都会被扫描到，加载为配置文件.

1. web.xml

    `public class CommonInitializer implements WebApplicationInitializer`

2. spring-servlet.xml

    `public class WebInitializer extends AbstractAnnotationConfigDispatcherServletInitializer`

    > 往上追溯查看源码，如下：

    ```
    public abstract class AbstractAnnotationConfigDispatcherServletInitializerextends AbstractDispatcherServletInitializer {}

    public abstract class AbstractDispatcherServletInitializer extends AbstractContextLoaderInitializer {}
	    public void onStartup(ServletContext servletContext) throws ServletException {
		    super.onStartup(servletContext);
		    registerDispatcherServlet(servletContext);
	    }

    public abstract class AbstractContextLoaderInitializer implements WebApplicationInitializer {}
	    public void onStartup(ServletContext servletContext) throws ServletException {
		    registerContextLoaderListener(servletContext);
	    }
    ```
    > 可以看出也实现了WebApplicationInitializer接口，并初始化了spring监听器ContextLoaderListener也初始化了springmvc的DispatcherServlet	

网上追溯源代码，查看继承下来的几个方法在源码中的位置，可以看出怎么实现的
