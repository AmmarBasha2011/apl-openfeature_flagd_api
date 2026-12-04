# مكتبة openfeature_flagd_api للغة APL

مكتبة openfeature للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `openfeature`.

## التثبيت

```
عمار مكتبة تحميل openfeature_flagd_api
```

أو من داخل مشروعك:

```apl
استورد openfeature
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `openfeature`، فلازم تكون متسطبة:

```
pip install openfeature-flagd-api
```

## الكلمات اللي بتضيفها

**220 عنصراً عربياً** (الدوال: 182، الثوابت: 38).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وبينفيتور_ابي_أضف_هاندلير` | `openfeature.api.add_handler` | دالة |
| `وبينفيتور_ابي_احذف_هاندلير` | `openfeature.api.remove_handler` | دالة |
| `وبينفيتور_ابي_امسح_بروفيديرس` | `openfeature.api.clear_providers` | دالة |
| `وبينفيتور_ابي_جلب_بروفيدير_ميتاداتا` | `openfeature.api.get_provider_metadata` | دالة |
| `وبينفيتور_ابي_جلب_كلينت` | `openfeature.api.get_client` | دالة |
| `وبينفيتور_ابي_شوتدون` | `openfeature.api.shutdown` | دالة |
| `وبينفيتور_ابي_ضبط_بروفيدير` | `openfeature.api.set_provider` | دالة |
| `وبينفيتور_ابي_ضبط_بروفيدير_اند_انتظار` | `openfeature.api.set_provider_and_wait` | دالة |
| `وبينفيتور_استثناء_افتح_فيتور_خطأ` | `openfeature.exception.OpenFeatureError` | دالة |
| `وبينفيتور_استثناء_بارس_خطأ` | `openfeature.exception.ParseError` | دالة |
| `وبينفيتور_استثناء_بروفيدير_فاتال_خطأ` | `openfeature.exception.ProviderFatalError` | دالة |
| `وبينفيتور_استثناء_بروفيدير_نوت_ريدي_خطأ` | `openfeature.exception.ProviderNotReadyError` | دالة |
| `وبينفيتور_استثناء_تارجيتينج_مفتاح_ميسينج_خطأ` | `openfeature.exception.TargetingKeyMissingError` | دالة |
| `وبينفيتور_استثناء_جينيرال_خطأ` | `openfeature.exception.GeneralError` | دالة |
| `وبينفيتور_استثناء_خطأ_كود` | `openfeature.exception.ErrorCode` | دالة |
| `وبينفيتور_استثناء_خطأ_كود_إلى_استثناء` | `openfeature.exception.ErrorCode.to_exception` | دالة |
| `وبينفيتور_استثناء_علم_نوت_فاوند_خطأ` | `openfeature.exception.FlagNotFoundError` | دالة |
| `وبينفيتور_استثناء_نوع_ميسماتش_خطأ` | `openfeature.exception.TypeMismatchError` | دالة |
| `وبينفيتور_استثناء_ينفاليد_كونتيكست_خطأ` | `openfeature.exception.InvalidContextError` | دالة |
| `وبينفيتور_بروفيدير_بروفيدير_ستاتوس` | `openfeature.provider.ProviderStatus` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير` | `openfeature.provider.FeatureProvider` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_اتاتش` | `openfeature.provider.FeatureProvider.attach` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_تراك` | `openfeature.provider.FeatureProvider.track` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_جلب_بروفيدير_هوكس` | `openfeature.provider.FeatureProvider.get_provider_hooks` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_جلب_ميتاداتا` | `openfeature.provider.FeatureProvider.get_metadata` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ديتاتش` | `openfeature.provider.FeatureProvider.detach` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_بولين_ديتيلس` | `openfeature.provider.FeatureProvider.resolve_boolean_details` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_بولين_ديتيلس_اسينك` | `openfeature.provider.FeatureProvider.resolve_boolean_details_async` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_عشري_ديتيلس` | `openfeature.provider.FeatureProvider.resolve_float_details` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_عشري_ديتيلس_اسينك` | `openfeature.provider.FeatureProvider.resolve_float_details_async` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_نص_ديتيلس` | `openfeature.provider.FeatureProvider.resolve_string_details` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_نص_ديتيلس_اسينك` | `openfeature.provider.FeatureProvider.resolve_string_details_async` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_وبجيكت_ديتيلس` | `openfeature.provider.FeatureProvider.resolve_object_details` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_وبجيكت_ديتيلس_اسينك` | `openfeature.provider.FeatureProvider.resolve_object_details_async` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_ينتيجير_ديتيلس` | `openfeature.provider.FeatureProvider.resolve_integer_details` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ريسولف_ينتيجير_ديتيلس_اسينك` | `openfeature.provider.FeatureProvider.resolve_integer_details_async` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_شوتدون` | `openfeature.provider.FeatureProvider.shutdown` | دالة |
| `وبينفيتور_بروفيدير_فيتور_بروفيدير_ينيتياليز` | `openfeature.provider.FeatureProvider.initialize` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير` | `openfeature.provider.AbstractProvider` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_اتاتش` | `openfeature.provider.AbstractProvider.attach` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_تراك` | `openfeature.provider.AbstractProvider.track` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_جلب_بروفيدير_هوكس` | `openfeature.provider.AbstractProvider.get_provider_hooks` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_جلب_ميتاداتا` | `openfeature.provider.AbstractProvider.get_metadata` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ديتاتش` | `openfeature.provider.AbstractProvider.detach` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_بولين_ديتيلس` | `openfeature.provider.AbstractProvider.resolve_boolean_details` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_بولين_ديتيلس_اسينك` | `openfeature.provider.AbstractProvider.resolve_boolean_details_async` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_عشري_ديتيلس` | `openfeature.provider.AbstractProvider.resolve_float_details` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_عشري_ديتيلس_اسينك` | `openfeature.provider.AbstractProvider.resolve_float_details_async` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_نص_ديتيلس` | `openfeature.provider.AbstractProvider.resolve_string_details` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_نص_ديتيلس_اسينك` | `openfeature.provider.AbstractProvider.resolve_string_details_async` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_وبجيكت_ديتيلس` | `openfeature.provider.AbstractProvider.resolve_object_details` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_وبجيكت_ديتيلس_اسينك` | `openfeature.provider.AbstractProvider.resolve_object_details_async` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_ينتيجير_ديتيلس` | `openfeature.provider.AbstractProvider.resolve_integer_details` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ريسولف_ينتيجير_ديتيلس_اسينك` | `openfeature.provider.AbstractProvider.resolve_integer_details_async` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_شوتدون` | `openfeature.provider.AbstractProvider.shutdown` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_يميت` | `openfeature.provider.AbstractProvider.emit` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_يميت_بروفيدير_خطأ` | `openfeature.provider.AbstractProvider.emit_provider_error` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_يميت_بروفيدير_ريدي` | `openfeature.provider.AbstractProvider.emit_provider_ready` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_يميت_بروفيدير_ستال` | `openfeature.provider.AbstractProvider.emit_provider_stale` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_يميت_بروفيدير_كونفيجوراتيون_تشانجيد` | `openfeature.provider.AbstractProvider.emit_provider_configuration_changed` | دالة |
| `وبينفيتور_بروفيدير_مجرد_بروفيدير_ينيتياليز` | `openfeature.provider.AbstractProvider.initialize` | دالة |
| `وبينفيتور_بروفيدير_ميتاداتا_ميتاداتا` | `openfeature.provider.metadata.Metadata` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير` | `openfeature.provider.no_op_provider.NoOpProvider` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_جلب_بروفيدير_هوكس` | `openfeature.provider.no_op_provider.NoOpProvider.get_provider_hooks` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_جلب_ميتاداتا` | `openfeature.provider.no_op_provider.NoOpProvider.get_metadata` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_ريسولف_بولين_ديتيلس` | `openfeature.provider.no_op_provider.NoOpProvider.resolve_boolean_details` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_ريسولف_عشري_ديتيلس` | `openfeature.provider.no_op_provider.NoOpProvider.resolve_float_details` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_ريسولف_نص_ديتيلس` | `openfeature.provider.no_op_provider.NoOpProvider.resolve_string_details` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_ريسولف_وبجيكت_ديتيلس` | `openfeature.provider.no_op_provider.NoOpProvider.resolve_object_details` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_نو_وب_بروفيدير_ريسولف_ينتيجير_ديتيلس` | `openfeature.provider.no_op_provider.NoOpProvider.resolve_integer_details` | دالة |
| `وبينفيتور_بروفيدير_نو_وب_ميتاداتا_نو_وب_ميتاداتا` | `openfeature.provider.no_op_metadata.NoOpMetadata` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير` | `openfeature.provider.in_memory_provider.InMemoryProvider` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_تراك` | `openfeature.provider.in_memory_provider.InMemoryProvider.track` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_جلب_بروفيدير_هوكس` | `openfeature.provider.in_memory_provider.InMemoryProvider.get_provider_hooks` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_جلب_ميتاداتا` | `openfeature.provider.in_memory_provider.InMemoryProvider.get_metadata` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_حدّث_أعلام` | `openfeature.provider.in_memory_provider.InMemoryProvider.update_flags` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_حدّث_علم` | `openfeature.provider.in_memory_provider.InMemoryProvider.update_flag` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_بولين_ديتيلس` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_boolean_details` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_بولين_ديتيلس_اسينك` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_boolean_details_async` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_عشري_ديتيلس` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_float_details` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_عشري_ديتيلس_اسينك` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_float_details_async` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_نص_ديتيلس` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_string_details` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_نص_ديتيلس_اسينك` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_string_details_async` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_وبجيكت_ديتيلس` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_object_details` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_وبجيكت_ديتيلس_اسينك` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_object_details_async` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_ينتيجير_ديتيلس` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_integer_details` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_ريسولف_ينتيجير_ديتيلس_اسينك` | `openfeature.provider.in_memory_provider.InMemoryProvider.resolve_integer_details_async` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_بروفيدير_علم` | `openfeature.provider.in_memory_provider.InMemoryProvider.flag` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_تراكينج_يفينت` | `openfeature.provider.in_memory_provider.InMemoryTrackingEvent` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_علم` | `openfeature.provider.in_memory_provider.InMemoryFlag` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_علم_ريسولف` | `openfeature.provider.in_memory_provider.InMemoryFlag.resolve` | دالة |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_ين_ميموري_ميتاداتا` | `openfeature.provider.in_memory_provider.InMemoryMetadata` | دالة |
| `وبينفيتور_تراك_تراكينج_يفينت_ديتيلس` | `openfeature.track.TrackingEventDetails` | دالة |
| `وبينفيتور_تراك_تراكينج_يفينت_ديتيلس_أضف` | `openfeature.track.TrackingEventDetails.add` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_امسح_ترانساكتيون_كونتيكست_بروباجاتور` | `openfeature.transaction_context.clear_transaction_context_propagator` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_ترانساكتيون_كونتيكست_بروباجاتور_ترانساكتيون_كونتيكست_بروباجاتور` | `openfeature.transaction_context.transaction_context_propagator.TransactionContextPropagator` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_ترانساكتيون_كونتيكست_بروباجاتور_ترانساكتيون_كونتيكست_بروباجاتور_جلب_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.transaction_context_propagator.TransactionContextPropagator.get_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_ترانساكتيون_كونتيكست_بروباجاتور_ترانساكتيون_كونتيكست_بروباجاتور_ضبط_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.transaction_context_propagator.TransactionContextPropagator.set_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_جلب_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.get_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_ضبط_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.set_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_ضبط_ترانساكتيون_كونتيكست_بروباجاتور` | `openfeature.transaction_context.set_transaction_context_propagator` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_كونتيكست_فار_ترانساكتيون_كونتيكست_بروباجاتور_كونتيكست_فارس_ترانساكتيون_كونتيكست_بروباجاتور` | `openfeature.transaction_context.context_var_transaction_context_propagator.ContextVarsTransactionContextPropagator` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_كونتيكست_فار_ترانساكتيون_كونتيكست_بروباجاتور_كونتيكست_فارس_ترانساكتيون_كونتيكست_بروباجاتور_جلب_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.context_var_transaction_context_propagator.ContextVarsTransactionContextPropagator.get_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_كونتيكست_فار_ترانساكتيون_كونتيكست_بروباجاتور_كونتيكست_فارس_ترانساكتيون_كونتيكست_بروباجاتور_ضبط_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.context_var_transaction_context_propagator.ContextVarsTransactionContextPropagator.set_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور` | `openfeature.transaction_context.no_op_transaction_context_propagator.NoOpTransactionContextPropagator` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور_جلب_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.no_op_transaction_context_propagator.NoOpTransactionContextPropagator.get_transaction_context` | دالة |
| `وبينفيتور_ترانساكتيون_كونتيكست_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور_نو_وب_ترانساكتيون_كونتيكست_بروباجاتور_ضبط_ترانساكتيون_كونتيكست` | `openfeature.transaction_context.no_op_transaction_context_propagator.NoOpTransactionContextPropagator.set_transaction_context` | دالة |
| `وبينفيتور_تيليميتري_إنشاء_يفالواتيون_يفينت` | `openfeature.telemetry.create_evaluation_event` | دالة |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت` | `openfeature.telemetry.attributes.TelemetryAttribute` | دالة |
| `وبينفيتور_تيليميتري_بودي_تيليميتري_بودي_فيلد` | `openfeature.telemetry.body.TelemetryBodyField` | دالة |
| `وبينفيتور_تيليميتري_ميتاداتا_تيليميتري_علم_ميتاداتا` | `openfeature.telemetry.metadata.TelemetryFlagMetadata` | دالة |
| `وبينفيتور_تيليميتري_يفالواتيون_يفينت` | `openfeature.telemetry.EvaluationEvent` | دالة |
| `وبينفيتور_علم_يفالواتيون_ريسون` | `openfeature.flag_evaluation.Reason` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_ريسولوتيون_ديتيلس` | `openfeature.flag_evaluation.FlagResolutionDetails` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_ريسولوتيون_ديتيلس_إلى_علم_يفالواتيون_ديتيلس` | `openfeature.flag_evaluation.FlagResolutionDetails.to_flag_evaluation_details` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_ريسولوتيون_ديتيلس_ريس_فور_خطأ` | `openfeature.flag_evaluation.FlagResolutionDetails.raise_for_error` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_نوع` | `openfeature.flag_evaluation.FlagType` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_يفالواتيون_خيارات` | `openfeature.flag_evaluation.FlagEvaluationOptions` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_يفالواتيون_ديتيلس` | `openfeature.flag_evaluation.FlagEvaluationDetails` | دالة |
| `وبينفيتور_علم_يفالواتيون_علم_يفالواتيون_ديتيلس_جلب_استثناء` | `openfeature.flag_evaluation.FlagEvaluationDetails.get_exception` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت` | `openfeature.client.OpenFeatureClient` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_أضف_هاندلير` | `openfeature.client.OpenFeatureClient.add_handler` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_أضف_هوكس` | `openfeature.client.OpenFeatureClient.add_hooks` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_احذف_هاندلير` | `openfeature.client.OpenFeatureClient.remove_handler` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_تراك` | `openfeature.client.OpenFeatureClient.track` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_بروفيدير_ستاتوس` | `openfeature.client.OpenFeatureClient.get_provider_status` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_بولين_ديتيلس` | `openfeature.client.OpenFeatureClient.get_boolean_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_بولين_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.get_boolean_details_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_بولين_قيمة` | `openfeature.client.OpenFeatureClient.get_boolean_value` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_بولين_قيمة_اسينك` | `openfeature.client.OpenFeatureClient.get_boolean_value_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_عشري_ديتيلس` | `openfeature.client.OpenFeatureClient.get_float_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_عشري_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.get_float_details_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_عشري_قيمة` | `openfeature.client.OpenFeatureClient.get_float_value` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_عشري_قيمة_اسينك` | `openfeature.client.OpenFeatureClient.get_float_value_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_ميتاداتا` | `openfeature.client.OpenFeatureClient.get_metadata` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_نص_ديتيلس` | `openfeature.client.OpenFeatureClient.get_string_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_نص_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.get_string_details_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_نص_قيمة` | `openfeature.client.OpenFeatureClient.get_string_value` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_نص_قيمة_اسينك` | `openfeature.client.OpenFeatureClient.get_string_value_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_وبجيكت_ديتيلس` | `openfeature.client.OpenFeatureClient.get_object_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_وبجيكت_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.get_object_details_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_وبجيكت_قيمة` | `openfeature.client.OpenFeatureClient.get_object_value` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_وبجيكت_قيمة_اسينك` | `openfeature.client.OpenFeatureClient.get_object_value_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_ينتيجير_ديتيلس` | `openfeature.client.OpenFeatureClient.get_integer_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_ينتيجير_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.get_integer_details_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_ينتيجير_قيمة` | `openfeature.client.OpenFeatureClient.get_integer_value` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_جلب_ينتيجير_قيمة_اسينك` | `openfeature.client.OpenFeatureClient.get_integer_value_async` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_يفالوات_علم_ديتيلس` | `openfeature.client.OpenFeatureClient.evaluate_flag_details` | دالة |
| `وبينفيتور_كلينت_افتح_فيتور_كلينت_يفالوات_علم_ديتيلس_اسينك` | `openfeature.client.OpenFeatureClient.evaluate_flag_details_async` | دالة |
| `وبينفيتور_كلينت_ريسولف_ديتيلس_كالابل` | `openfeature.client.ResolveDetailsCallable` | دالة |
| `وبينفيتور_كلينت_ريسولف_ديتيلس_كالابل_اسينك` | `openfeature.client.ResolveDetailsCallableAsync` | دالة |
| `وبينفيتور_كلينت_كلينت_ميتاداتا` | `openfeature.client.ClientMetadata` | دالة |
| `وبينفيتور_هوك_أضف_هوكس` | `openfeature.hook.add_hooks` | دالة |
| `وبينفيتور_هوك_امسح_هوكس` | `openfeature.hook.clear_hooks` | دالة |
| `وبينفيتور_هوك_تسجيل_هوك_تسجيل_هوك` | `openfeature.hook.logging_hook.LoggingHook` | دالة |
| `وبينفيتور_هوك_تسجيل_هوك_تسجيل_هوك_بعد` | `openfeature.hook.logging_hook.LoggingHook.after` | دالة |
| `وبينفيتور_هوك_تسجيل_هوك_تسجيل_هوك_خطأ` | `openfeature.hook.logging_hook.LoggingHook.error` | دالة |
| `وبينفيتور_هوك_تسجيل_هوك_تسجيل_هوك_قبل` | `openfeature.hook.logging_hook.LoggingHook.before` | دالة |
| `وبينفيتور_هوك_جلب_هوكس` | `openfeature.hook.get_hooks` | دالة |
| `وبينفيتور_هوك_هوك` | `openfeature.hook.Hook` | دالة |
| `وبينفيتور_هوك_هوك_بعد` | `openfeature.hook.Hook.after` | دالة |
| `وبينفيتور_هوك_هوك_خطأ` | `openfeature.hook.Hook.error` | دالة |
| `وبينفيتور_هوك_هوك_سوبورتس_علم_قيمة_نوع` | `openfeature.hook.Hook.supports_flag_value_type` | دالة |
| `وبينفيتور_هوك_هوك_فينالي_بعد` | `openfeature.hook.Hook.finally_after` | دالة |
| `وبينفيتور_هوك_هوك_قبل` | `openfeature.hook.Hook.before` | دالة |
| `وبينفيتور_هوك_هوك_كونتيكست` | `openfeature.hook.HookContext` | دالة |
| `وبينفيتور_هوك_هوك_نوع` | `openfeature.hook.HookType` | دالة |
| `وبينفيتور_يفالواتيون_كونتيكست_امسح_يفالواتيون_كونتيكست` | `openfeature.evaluation_context.clear_evaluation_context` | دالة |
| `وبينفيتور_يفالواتيون_كونتيكست_جلب_يفالواتيون_كونتيكست` | `openfeature.evaluation_context.get_evaluation_context` | دالة |
| `وبينفيتور_يفالواتيون_كونتيكست_ضبط_يفالواتيون_كونتيكست` | `openfeature.evaluation_context.set_evaluation_context` | دالة |
| `وبينفيتور_يفالواتيون_كونتيكست_يفالواتيون_كونتيكست` | `openfeature.evaluation_context.EvaluationContext` | دالة |
| `وبينفيتور_يفالواتيون_كونتيكست_يفالواتيون_كونتيكست_ميرج` | `openfeature.evaluation_context.EvaluationContext.merge` | دالة |
| `وبينفيتور_يفينت_بروفيدير_يفينت` | `openfeature.event.ProviderEvent` | دالة |
| `وبينفيتور_يفينت_بروفيدير_يفينت_ديتيلس` | `openfeature.event.ProviderEventDetails` | دالة |
| `وبينفيتور_يفينت_يفينت_ديتيلس` | `openfeature.event.EventDetails` | دالة |
| `وبينفيتور_يفينت_يفينت_ديتيلس_فروم_بروفيدير_يفينت_ديتيلس` | `openfeature.event.EventDetails.from_provider_event_details` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع_اسحب` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType.pop` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع_اسحب_عنصراً` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType.popitem` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع_امسح` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType.clear` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع_حدّث` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType.update` | دالة |
| `وبينفيتور_يموتابل_قاموس_مابينج_بروكسي_نوع_مابينج_بروكسي_نوع_ضبط_افتراضي` | `openfeature.immutable_dict.mapping_proxy_type.MappingProxyType.setdefault` | دالة |
| `وبينفيتور_استثناء_خطأ_كود_FLAG_NOT_FOUND` | `openfeature.exception.ErrorCode.FLAG_NOT_FOUND` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_PARSE_ERROR` | `openfeature.exception.ErrorCode.PARSE_ERROR` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_TYPE_ميسماتش` | `openfeature.exception.ErrorCode.TYPE_MISMATCH` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_بروفيدير_FATAL` | `openfeature.exception.ErrorCode.PROVIDER_FATAL` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_بروفيدير_NOT_READY` | `openfeature.exception.ErrorCode.PROVIDER_NOT_READY` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_تارجيتينج_KEY_ميسينج` | `openfeature.exception.ErrorCode.TARGETING_KEY_MISSING` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_جينيرال` | `openfeature.exception.ErrorCode.GENERAL` | ثابت |
| `وبينفيتور_استثناء_خطأ_كود_ينفاليد_كونتيكست` | `openfeature.exception.ErrorCode.INVALID_CONTEXT` | ثابت |
| `وبينفيتور_بروفيدير_نو_وب_بروفيدير_باسيد_IN_افتراضي` | `openfeature.provider.no_op_provider.PASSED_IN_DEFAULT` | ثابت |
| `وبينفيتور_بروفيدير_ين_ميموري_بروفيدير_باسيد_IN_افتراضي` | `openfeature.provider.in_memory_provider.PASSED_IN_DEFAULT` | ثابت |
| `وبينفيتور_تيليميتري_FLAG_يفالواتيون_EVENT_NAME` | `openfeature.telemetry.FLAG_EVALUATION_EVENT_NAME` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_ERROR_TYPE` | `openfeature.telemetry.attributes.TelemetryAttribute.ERROR_TYPE` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_KEY` | `openfeature.telemetry.attributes.TelemetryAttribute.KEY` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_SET_ID` | `openfeature.telemetry.attributes.TelemetryAttribute.SET_ID` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_بروفيدير_NAME` | `openfeature.telemetry.attributes.TelemetryAttribute.PROVIDER_NAME` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_فاريانت` | `openfeature.telemetry.attributes.TelemetryAttribute.VARIANT` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_فيرسيون` | `openfeature.telemetry.attributes.TelemetryAttribute.VERSION` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_كونتيكست_ID` | `openfeature.telemetry.attributes.TelemetryAttribute.CONTEXT_ID` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_يفالواتيون_ERROR_ميساج` | `openfeature.telemetry.attributes.TelemetryAttribute.EVALUATION_ERROR_MESSAGE` | ثابت |
| `وبينفيتور_تيليميتري_اتريبوتيس_تيليميتري_اتريبوت_يفالواتيون_ريسون` | `openfeature.telemetry.attributes.TelemetryAttribute.EVALUATION_REASON` | ثابت |
| `وبينفيتور_تيليميتري_بودي_تيليميتري_بودي_فيلد_VALUE` | `openfeature.telemetry.body.TelemetryBodyField.VALUE` | ثابت |
| `وبينفيتور_تيليميتري_ميتاداتا_تيليميتري_علم_ميتاداتا_FLAG_SET_ID` | `openfeature.telemetry.metadata.TelemetryFlagMetadata.FLAG_SET_ID` | ثابت |
| `وبينفيتور_تيليميتري_ميتاداتا_تيليميتري_علم_ميتاداتا_فيرسيون` | `openfeature.telemetry.metadata.TelemetryFlagMetadata.VERSION` | ثابت |
| `وبينفيتور_تيليميتري_ميتاداتا_تيليميتري_علم_ميتاداتا_كونتيكست_ID` | `openfeature.telemetry.metadata.TelemetryFlagMetadata.CONTEXT_ID` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_ERROR` | `openfeature.flag_evaluation.Reason.ERROR` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_SPLIT` | `openfeature.flag_evaluation.Reason.SPLIT` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_STALE` | `openfeature.flag_evaluation.Reason.STALE` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_افتراضي` | `openfeature.flag_evaluation.Reason.DEFAULT` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_تارجيتينج_MATCH` | `openfeature.flag_evaluation.Reason.TARGETING_MATCH` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_ديسابليد` | `openfeature.flag_evaluation.Reason.DISABLED` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_ستاتيك` | `openfeature.flag_evaluation.Reason.STATIC` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_مخزّن` | `openfeature.flag_evaluation.Reason.CACHED` | ثابت |
| `وبينفيتور_علم_يفالواتيون_ريسون_ونكنون` | `openfeature.flag_evaluation.Reason.UNKNOWN` | ثابت |
| `وبينفيتور_علم_يفالواتيون_علم_نوع_FLOAT` | `openfeature.flag_evaluation.FlagType.FLOAT` | ثابت |
| `وبينفيتور_علم_يفالواتيون_علم_نوع_بولين` | `openfeature.flag_evaluation.FlagType.BOOLEAN` | ثابت |
| `وبينفيتور_علم_يفالواتيون_علم_نوع_نص` | `openfeature.flag_evaluation.FlagType.STRING` | ثابت |
| `وبينفيتور_علم_يفالواتيون_علم_نوع_وبجيكت` | `openfeature.flag_evaluation.FlagType.OBJECT` | ثابت |
| `وبينفيتور_علم_يفالواتيون_علم_نوع_ينتيجير` | `openfeature.flag_evaluation.FlagType.INTEGER` | ثابت |
