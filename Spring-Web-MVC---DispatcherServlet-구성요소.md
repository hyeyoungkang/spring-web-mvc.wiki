	/**
	 * Initialize the strategy objects that this servlet uses.
	 * <p>May be overridden in subclasses in order to initialize further strategy objects.
	 */
	protected void initStrategies(ApplicationContext context) {
		initMultipartResolver(context);
		initLocaleResolver(context);
		initThemeResolver(context);
		initHandlerMappings(context);
		initHandlerAdapters(context);
		initHandlerExceptionResolvers(context);
		initRequestToViewNameTranslator(context);
		initViewResolvers(context);
		initFlashMapManager(context);
	}

구성요소 
1. MultipartResolver
2. LocalResolver
3. ThemeResolver
4. HandlerMapping
5. HandlerAdapter
6. HandlerExceptionResolvers
7. RequestToViewNameTranslator
8. ViewResolvers
9. FlashMapManager


