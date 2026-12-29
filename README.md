Last updated: 2026-12-27

# مكتبة cogniweave للغة APL

مكتبة cogniweave للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `cogniweave`.

## التثبيت

```
عمار مكتبة تحميل cogniweave
```

أو من داخل مشروعك:

```apl
استورد cogniweave
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `cogniweave`، فلازم تكون متسطبة:

```
pip install cogniweave
```

## الكلمات اللي بتضيفها

**355 عنصراً عربياً** (الدوال: 305، الثوابت: 50).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_إعداد_أساس_سيتينجس` | `cogniweave.config.BaseSettings` | دالة |
| `مكتبة_إعداد_أساس_سيتينجس_ساورك` | `cogniweave.config.BaseSettingsSource` | دالة |
| `مكتبة_إعداد_إعداد` | `cogniweave.config.Config` | دالة |
| `مكتبة_إعداد_برومبت_قيم` | `cogniweave.config.PromptValues` | دالة |
| `مكتبة_إعداد_برومبت_قيم_إعداد` | `cogniweave.config.PromptValuesConfig` | دالة |
| `مكتبة_إعداد_جلب_إعداد` | `cogniweave.config.get_config` | دالة |
| `مكتبة_إعداد_دوت_ملف_سيتينجس_ساورك` | `cogniweave.config.DotFileSettingsSource` | دالة |
| `مكتبة_إعداد_دوت_ينف_سيتينجس_ساورك` | `cogniweave.config.DotEnvSettingsSource` | دالة |
| `مكتبة_إعداد_سيتينجس_إعداد` | `cogniweave.config.SettingsConfig` | دالة |
| `مكتبة_إعداد_سيتينجس_خطأ` | `cogniweave.config.SettingsError` | دالة |
| `مكتبة_إعداد_شورت_ميموري_إعداد` | `cogniweave.config.ShortMemoryConfig` | دالة |
| `مكتبة_إعداد_لونج_ميموري_إعداد` | `cogniweave.config.LongMemoryConfig` | دالة |
| `مكتبة_إعداد_موديل_فيلد` | `cogniweave.config.ModelField` | دالة |
| `مكتبة_إعداد_موديل_فيلدس` | `cogniweave.config.model_fields` | دالة |
| `مكتبة_إعداد_ينف` | `cogniweave.config.Env` | دالة |
| `مكتبة_إعداد_ينيت_إعداد` | `cogniweave.config.init_config` | دالة |
| `مكتبة_إعداد_ينيت_سيتينجس_ساورك` | `cogniweave.config.InitSettingsSource` | دالة |
| `مكتبة_برومبت_قيم_أساس_أساس_برومبت_قيمة` | `cogniweave.prompt_values.base.BasePromptValue` | دالة |
| `مكتبة_برومبت_قيم_أساس_أساس_برومبت_قيمة_إلى_ميساجيس` | `cogniweave.prompt_values.base.BasePromptValue.to_messages` | دالة |
| `مكتبة_برومبت_قيم_أساس_أساس_برومبت_قيمة_جلب_لك_ناميسباك` | `cogniweave.prompt_values.base.BasePromptValue.get_lc_namespace` | دالة |
| `مكتبة_برومبت_قيم_أساس_أساس_برومبت_قيمة_هل_لك_سيرياليزابل` | `cogniweave.prompt_values.base.BasePromptValue.is_lc_serializable` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_سيستيم_برومبت_قيمة` | `cogniweave.prompt_values.base.MultilingualSystemPromptValue` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_سيستيم_برومبت_قيمة_إلى_ميساجيس` | `cogniweave.prompt_values.base.MultilingualSystemPromptValue.to_messages` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_سيستيم_برومبت_قيمة_ليتيرال_زه_ين` | `cogniweave.prompt_values.base.MultilingualSystemPromptValue[Literal['zh', 'en']]` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_نص_برومبت_قيمة` | `cogniweave.prompt_values.base.MultilingualStringPromptValue` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_نص_برومبت_قيمة_إلى_ميساجيس` | `cogniweave.prompt_values.base.MultilingualStringPromptValue.to_messages` | دالة |
| `مكتبة_برومبت_قيم_أساس_مولتيلينجوال_نص_برومبت_قيمة_ليتيرال_زه_ين` | `cogniweave.prompt_values.base.MultilingualStringPromptValue[Literal['zh', 'en']]` | دالة |
| `مكتبة_برومبتس_ريتش_AI_ميساج_برومبت_تيمبلات` | `cogniweave.prompts.RichAIMessagePromptTemplate` | دالة |
| `مكتبة_برومبتس_ريتش_AI_ميساج_برومبت_تيمبلات_موديل_بوست_ينيت` | `cogniweave.prompts.RichAIMessagePromptTemplate.model_post_init` | دالة |
| `مكتبة_برومبتس_ريتش_سيستيم_ميساج_برومبت_تيمبلات` | `cogniweave.prompts.RichSystemMessagePromptTemplate` | دالة |
| `مكتبة_برومبتس_ريتش_سيستيم_ميساج_برومبت_تيمبلات_موديل_بوست_ينيت` | `cogniweave.prompts.RichSystemMessagePromptTemplate.model_post_init` | دالة |
| `مكتبة_برومبتس_ريتش_هومان_ميساج_برومبت_تيمبلات` | `cogniweave.prompts.RichHumanMessagePromptTemplate` | دالة |
| `مكتبة_برومبتس_ريتش_هومان_ميساج_برومبت_تيمبلات_موديل_بوست_ينيت` | `cogniweave.prompts.RichHumanMessagePromptTemplate.model_post_init` | دالة |
| `مكتبة_برومبتس_ميساج_سيجمينتس_بلاسيهولدير` | `cogniweave.prompts.MessageSegmentsPlaceholder` | دالة |
| `مكتبة_برومبتس_ميساج_سيجمينتس_بلاسيهولدير_افورمات` | `cogniweave.prompts.MessageSegmentsPlaceholder.aformat` | دالة |
| `مكتبة_برومبتس_ميساج_سيجمينتس_بلاسيهولدير_بريتي_ريبر` | `cogniweave.prompts.MessageSegmentsPlaceholder.pretty_repr` | دالة |
| `مكتبة_برومبتس_ميساج_سيجمينتس_بلاسيهولدير_فورمات` | `cogniweave.prompts.MessageSegmentsPlaceholder.format` | دالة |
| `مكتبة_تيبينج_لينينت_يسوبكلاس` | `cogniweave.typing.lenient_issubclass` | دالة |
| `مكتبة_تيبينج_نوت_جيفين` | `cogniweave.typing.NotGiven` | دالة |
| `مكتبة_تيبينج_نوع_هل_كومبليكس` | `cogniweave.typing.type_is_complex` | دالة |
| `مكتبة_تيبينج_وريجين_هل_اتحاد` | `cogniweave.typing.origin_is_union` | دالة |
| `مكتبة_تيبينج_وريجين_هل_انوتاتيد` | `cogniweave.typing.origin_is_annotated` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_ساف_مسار` | `cogniweave.vector_stores.base.SavePath` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS` | `cogniweave.vector_stores.base.LazyFAISS` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_أقصى_مارجينال_ريليفانك_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.base.LazyFAISS.max_marginal_relevance_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_احذف` | `cogniweave.vector_stores.base.LazyFAISS.delete` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_اساف_لوكال` | `cogniweave.vector_stores.base.LazyFAISS.asave_local` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_اسيميلاريتي_سيرتش_ويث_سكور_حسب_ثريشولد` | `cogniweave.vector_stores.base.LazyFAISS.asimilarity_search_with_score_by_threshold` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_حمّل_لوكال` | `cogniweave.vector_stores.base.LazyFAISS.load_local` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_ساف_لوكال` | `cogniweave.vector_stores.base.LazyFAISS.save_local` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_سيميلاريتي_سيرتش_ويث_سكور_حسب_ثريشولد` | `cogniweave.vector_stores.base.LazyFAISS.similarity_search_with_score_by_threshold` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_سيميلاريتي_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.base.LazyFAISS.similarity_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_كسول_FAISS_ميرج_فروم` | `cogniweave.vector_stores.base.LazyFAISS.merge_from` | دالة |
| `مكتبة_فيكتور_ستوريس_أساس_ونينيتياليزيد_وارنينج` | `cogniweave.vector_stores.base.UninitializedWarning` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاج_دوكومينت_يد` | `cogniweave.vector_stores.tags.TagDocumentId` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور` | `cogniweave.vector_stores.tags.TagsVectorStore` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_أضف_تاجس` | `cogniweave.vector_stores.tags.TagsVectorStore.add_tags` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_أضف_تاجس_جمّع` | `cogniweave.vector_stores.tags.TagsVectorStore.add_tags_group` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_أقصى_مارجينال_ريليفانك_سيرتش` | `cogniweave.vector_stores.tags.TagsVectorStore.max_marginal_relevance_search` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_أقصى_مارجينال_ريليفانك_سيرتش_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.max_marginal_relevance_search_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_أقصى_مارجينال_ريليفانك_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.max_marginal_relevance_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_احذف_تاجس` | `cogniweave.vector_stores.tags.TagsVectorStore.delete_tags` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_احذف_دوكس` | `cogniweave.vector_stores.tags.TagsVectorStore.delete_docs` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اد_تاجس` | `cogniweave.vector_stores.tags.TagsVectorStore.aadd_tags` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اد_تاجس_جمّع` | `cogniweave.vector_stores.tags.TagsVectorStore.aadd_tags_group` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اساف_لوكال` | `cogniweave.vector_stores.tags.TagsVectorStore.asave_local` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اسيميلاريتي_سيرتش` | `cogniweave.vector_stores.tags.TagsVectorStore.asimilarity_search` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اسيميلاريتي_سيرتش_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.asimilarity_search_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اسيميلاريتي_سيرتش_ويث_سكور` | `cogniweave.vector_stores.tags.TagsVectorStore.asimilarity_search_with_score` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اسيميلاريتي_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.asimilarity_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اماكس_مارجينال_ريليفانك_سيرتش` | `cogniweave.vector_stores.tags.TagsVectorStore.amax_marginal_relevance_search` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اماكس_مارجينال_ريليفانك_سيرتش_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.amax_marginal_relevance_search_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_اماكس_مارجينال_ريليفانك_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.amax_marginal_relevance_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_جلب_حسب_يدس` | `cogniweave.vector_stores.tags.TagsVectorStore.get_by_ids` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_ساف_لوكال` | `cogniweave.vector_stores.tags.TagsVectorStore.save_local` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_سيميلاريتي_سيرتش` | `cogniweave.vector_stores.tags.TagsVectorStore.similarity_search` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_سيميلاريتي_سيرتش_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.similarity_search_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_سيميلاريتي_سيرتش_ويث_سكور` | `cogniweave.vector_stores.tags.TagsVectorStore.similarity_search_with_score` | دالة |
| `مكتبة_فيكتور_ستوريس_تاجس_تاجس_فيكتور_ستور_سيميلاريتي_سيرتش_ويث_سكور_حسب_فيكتور` | `cogniweave.vector_stores.tags.TagsVectorStore.similarity_search_with_score_by_vector` | دالة |
| `مكتبة_فيكتور_ستوريس_ميتا_ميتا_بيانات` | `cogniweave.vector_stores.meta.MetaData` | دالة |
| `مكتبة_فيكتور_ستوريس_ميتا_ميتا_ستور` | `cogniweave.vector_stores.meta.MetaStore` | دالة |
| `مكتبة_فيكتور_ستوريس_ميتا_ميتا_ستور_أضف` | `cogniweave.vector_stores.meta.MetaStore.add` | دالة |
| `مكتبة_فيكتور_ستوريس_ميتا_ميتا_ستور_احذف` | `cogniweave.vector_stores.meta.MetaStore.delete` | دالة |
| `مكتبة_فيكتور_ستوريس_ميتا_ميتا_ستور_سيرتش` | `cogniweave.vector_stores.meta.MetaStore.search` | دالة |
| `مكتبة_كلي_ديمو` | `cogniweave.cli.demo` | دالة |
| `مكتبة_كلي_مين` | `cogniweave.cli.main` | دالة |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_شورت_تيرم_ميموري_برومبت_قيمة` | `cogniweave.core.prompt_values.short_memory.ShortTermMemoryPromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_شورت_ميموري_تاجس_برومبت_قيمة` | `cogniweave.core.prompt_values.short_memory.ShortMemoryTagsPromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_شورت_ميموري_سوماري_برومبت_قيمة` | `cogniweave.core.prompt_values.short_memory.ShortMemorySummaryPromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_لونج_تيرم_ميموري_برومبت_قيمة` | `cogniweave.core.prompt_values.long_memory.LongTermMemoryPromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_لونج_ميموري_حدّث_برومبت_قيمة` | `cogniweave.core.prompt_values.long_memory.LongMemoryUpdatePromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_لونج_ميموري_يكستراكت_برومبت_قيمة` | `cogniweave.core.prompt_values.long_memory.LongMemoryExtractPromptValue` | دالة |
| `مكتبة_كور_برومبت_قيم_نهاية_ديتيكتور_نهاية_ديتيكتور_برومبت_قيمة` | `cogniweave.core.prompt_values.end_detector.EndDetectorPromptValue` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات_إلى_تيمبلات_قاموس` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate.to_template_dict` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات_بريبروسيس_ينبوت` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate.preprocess_input` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات_حمّل` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate.load` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات_فروم_تيمبلات` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate.from_template` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_برومبت_تيمبلات_فورمات` | `cogniweave.core.prompts.short_memory.ShortMemoryPromptTemplate.format` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_شورت_ميموري_تيمبلات_قاموس` | `cogniweave.core.prompts.short_memory.ShortMemoryTemplateDict` | دالة |
| `مكتبة_كور_برومبتس_شورت_ميموري_فورمات_تاريخ_ووقت_ريلاتيف` | `cogniweave.core.prompts.short_memory.format_datetime_relative` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_برومبت_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryPromptTemplate` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_برومبت_تيمبلات_إلى_تيمبلات_قاموس` | `cogniweave.core.prompts.long_memory.LongMemoryPromptTemplate.to_template_dict` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_برومبت_تيمبلات_حمّل` | `cogniweave.core.prompts.long_memory.LongMemoryPromptTemplate.load` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_برومبت_تيمبلات_سيتوب_بارتيال_فاريابليس` | `cogniweave.core.prompts.long_memory.LongMemoryPromptTemplate.setup_partial_variables` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_برومبت_تيمبلات_فروم_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryPromptTemplate.from_template` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_تيمبلات_قاموس` | `cogniweave.core.prompts.long_memory.LongMemoryTemplateDict` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_ميرج_برومبت_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryMergePromptTemplate` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_ميرج_برومبت_تيمبلات_بريبروسيس_ينبوت` | `cogniweave.core.prompts.long_memory.LongMemoryMergePromptTemplate.preprocess_input` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_ميرج_برومبت_تيمبلات_فروم_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryMergePromptTemplate.from_template` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_يكستراكت_برومبت_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryExtractPromptTemplate` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_يكستراكت_برومبت_تيمبلات_أضف_بارتيال_فاريابليس` | `cogniweave.core.prompts.long_memory.LongMemoryExtractPromptTemplate.add_partial_variables` | دالة |
| `مكتبة_كور_برومبتس_لونج_ميموري_لونج_ميموري_يكستراكت_برومبت_تيمبلات_فروم_تيمبلات` | `cogniweave.core.prompts.long_memory.LongMemoryExtractPromptTemplate.from_template` | دالة |
| `مكتبة_كور_رونابليس_ميموري_ماكير_رونابل_ويث_ميموري_ماكير` | `cogniweave.core.runnables.memory_maker.RunnableWithMemoryMaker` | دالة |
| `مكتبة_كور_رونابليس_ميموري_ماكير_رونابل_ويث_ميموري_ماكير_جلب_اوتبوت_ستشيما` | `cogniweave.core.runnables.memory_maker.RunnableWithMemoryMaker.get_output_schema` | دالة |
| `مكتبة_كور_رونابليس_ميموري_ماكير_رونابل_ويث_ميموري_ماكير_جلب_ينبوت_ستشيما` | `cogniweave.core.runnables.memory_maker.RunnableWithMemoryMaker.get_input_schema` | دالة |
| `مكتبة_كور_رونابليس_ميموري_ماكير_رونابل_ويث_ميموري_ماكير_موديل_بوست_ينيت` | `cogniweave.core.runnables.memory_maker.RunnableWithMemoryMaker.model_post_init` | دالة |
| `مكتبة_كور_رونابليس_نهاية_ديتيكتور_رونابل_ويث_نهاية_ديتيكتور` | `cogniweave.core.runnables.end_detector.RunnableWithEndDetector` | دالة |
| `مكتبة_كور_رونابليس_نهاية_ديتيكتور_رونابل_ويث_نهاية_ديتيكتور_جلب_اوتبوت_ستشيما` | `cogniweave.core.runnables.end_detector.RunnableWithEndDetector.get_output_schema` | دالة |
| `مكتبة_كور_رونابليس_نهاية_ديتيكتور_رونابل_ويث_نهاية_ديتيكتور_جلب_ينبوت_ستشيما` | `cogniweave.core.runnables.end_detector.RunnableWithEndDetector.get_input_schema` | دالة |
| `مكتبة_كور_رونابليس_نهاية_ديتيكتور_رونابل_ويث_نهاية_ديتيكتور_موديل_بوست_ينيت` | `cogniweave.core.runnables.end_detector.RunnableWithEndDetector.model_post_init` | دالة |
| `مكتبة_كور_رونابليس_هيستوري_ستور_رونابل_ويث_هيستوري_ستور` | `cogniweave.core.runnables.history_store.RunnableWithHistoryStore` | دالة |
| `مكتبة_كور_رونابليس_هيستوري_ستور_رونابل_ويث_هيستوري_ستور_جلب_اوتبوت_ستشيما` | `cogniweave.core.runnables.history_store.RunnableWithHistoryStore.get_output_schema` | دالة |
| `مكتبة_كور_رونابليس_هيستوري_ستور_رونابل_ويث_هيستوري_ستور_جلب_ينبوت_ستشيما` | `cogniweave.core.runnables.history_store.RunnableWithHistoryStore.get_input_schema` | دالة |
| `مكتبة_كور_رونابليس_هيستوري_ستور_رونابل_ويث_هيستوري_ستور_موديل_بوست_ينيت` | `cogniweave.core.runnables.history_store.RunnableWithHistoryStore.model_post_init` | دالة |
| `مكتبة_كور_ميموري_ماكير_سوماري_سوماري_ميموري_ماكير` | `cogniweave.core.memory_maker.summary.SummaryMemoryMaker` | دالة |
| `مكتبة_كور_ميموري_ماكير_سوماري_سوماري_ميموري_ماكير_ينفوك` | `cogniweave.core.memory_maker.summary.SummaryMemoryMaker.ainvoke` | دالة |
| `مكتبة_كور_ميموري_ماكير_سوماري_سوماري_ميموري_ماكير_ينفوك_2` | `cogniweave.core.memory_maker.summary.SummaryMemoryMaker.invoke` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_تاجس` | `cogniweave.core.memory_maker.short_memory.ShortTermTags` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_سوماري` | `cogniweave.core.memory_maker.short_memory.ShortTermSummary` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_ميموري_ماكير` | `cogniweave.core.memory_maker.short_memory.ShortTermMemoryMaker` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_ميموري_ماكير_بويلد_سلسلة_يف_نيديد` | `cogniweave.core.memory_maker.short_memory.ShortTermMemoryMaker.build_chain_if_needed` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_ميموري_ماكير_ينفوك` | `cogniweave.core.memory_maker.short_memory.ShortTermMemoryMaker.ainvoke` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_شورت_تيرم_ميموري_ماكير_ينفوك_2` | `cogniweave.core.memory_maker.short_memory.ShortTermMemoryMaker.invoke` | دالة |
| `مكتبة_كور_ميموري_ماكير_شورت_ميموري_كونتيكست_تاجس` | `cogniweave.core.memory_maker.short_memory.ContextTags` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_اوتبوت` | `cogniweave.core.memory_maker.long_memory.LongTermOutput` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_بيدانتيك_سوماري` | `cogniweave.core.memory_maker.long_memory.LongTermPydanticSummary` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_جسون_يكستراكت` | `cogniweave.core.memory_maker.long_memory.LongTermJsonExtract` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_ميموري_ماكير` | `cogniweave.core.memory_maker.long_memory.LongTermMemoryMaker` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_ميموري_ماكير_بويلد_سلسلة_يف_نيديد` | `cogniweave.core.memory_maker.long_memory.LongTermMemoryMaker.build_chain_if_needed` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_ميموري_ماكير_ينفوك` | `cogniweave.core.memory_maker.long_memory.LongTermMemoryMaker.ainvoke` | دالة |
| `مكتبة_كور_ميموري_ماكير_لونج_ميموري_لونج_تيرم_ميموري_ماكير_ينفوك_2` | `cogniweave.core.memory_maker.long_memory.LongTermMemoryMaker.invoke` | دالة |
| `مكتبة_كور_نهاية_ديتيكتور_كونفيرساتيون_نهاية_كلاسيفير` | `cogniweave.core.end_detector.ConversationEndClassifier` | دالة |
| `مكتبة_كور_نهاية_ديتيكتور_كونفيرساتيون_نهاية_نتيجة` | `cogniweave.core.end_detector.ConversationEndResult` | دالة |
| `مكتبة_كور_نهاية_ديتيكتور_نهاية_ديتيكتور` | `cogniweave.core.end_detector.EndDetector` | دالة |
| `مكتبة_كور_نهاية_ديتيكتور_نهاية_ديتيكتور_ينفوك` | `cogniweave.core.end_detector.EndDetector.ainvoke` | دالة |
| `مكتبة_كور_نهاية_ديتيكتور_نهاية_ديتيكتور_ينفوك_2` | `cogniweave.core.end_detector.EndDetector.invoke` | دالة |
| `مكتبة_كور_وقت_سبليتير_أساس_أساس_وقت_سبليتير` | `cogniweave.core.time_splitter.base.BaseTimeSplitter` | دالة |
| `مكتبة_كور_وقت_سبليتير_أساس_أساس_وقت_سبليتير_ينفوك` | `cogniweave.core.time_splitter.base.BaseTimeSplitter.ainvoke` | دالة |
| `مكتبة_كور_وقت_سبليتير_أساس_أساس_وقت_سبليتير_ينفوك_2` | `cogniweave.core.time_splitter.base.BaseTimeSplitter.invoke` | دالة |
| `مكتبة_كور_وقت_سبليتير_سبليتير_وقت_سبليتير` | `cogniweave.core.time_splitter.splitter.TimeSplitter` | دالة |
| `مكتبة_كور_وقت_سبليتير_سبليتير_وقت_سبليتير_ينفوك` | `cogniweave.core.time_splitter.splitter.TimeSplitter.ainvoke` | دالة |
| `مكتبة_كور_وقت_سبليتير_سبليتير_وقت_سبليتير_ينفوك_2` | `cogniweave.core.time_splitter.splitter.TimeSplitter.invoke` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_ديناميك_ديكي_كالكولاتور` | `cogniweave.core.time_splitter.manager.DynamicDecayCalculator` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_ديناميك_ديكي_كالكولاتور_كومبوت` | `cogniweave.core.time_splitter.manager.DynamicDecayCalculator.compute` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي` | `cogniweave.core.time_splitter.manager.DensityStrategy` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_كالكولاتور` | `cogniweave.core.time_splitter.manager.DensityCalculator` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_كالكولاتور_كالكولات` | `cogniweave.core.time_splitter.manager.DensityCalculator.calculate` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_سيجمويد` | `cogniweave.core.time_splitter.manager.Sigmoid` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_شرط_دينسيتي_ماناجير` | `cogniweave.core.time_splitter.manager.ConditionDensityManager` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_شرط_دينسيتي_ماناجير_اوبدات_شرط_دينسيتي` | `cogniweave.core.time_splitter.manager.ConditionDensityManager.aupdate_condition_density` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_شرط_دينسيتي_ماناجير_جلب_دينسيتي_ويغت` | `cogniweave.core.time_splitter.manager.ConditionDensityManager.get_density_weight` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_شرط_دينسيتي_ماناجير_حدّث_شرط_دينسيتي` | `cogniweave.core.time_splitter.manager.ConditionDensityManager.update_condition_density` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_شرط_دينسيتي_ماناجير_موديل_بوست_ينيت` | `cogniweave.core.time_splitter.manager.ConditionDensityManager.model_post_init` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_وقت_وهيل` | `cogniweave.core.time_splitter.manager.TimeWheel` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_وقت_وهيل_أضف` | `cogniweave.core.time_splitter.manager.TimeWheel.add` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_وقت_وهيل_جلب_كل` | `cogniweave.core.time_splitter.manager.TimeWheel.get_all` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_وقت_وهيل_هل_يمبتي` | `cogniweave.core.time_splitter.manager.TimeWheel.is_empty` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_ويغتيد_متوسط_كالكولاتور` | `cogniweave.core.time_splitter.manager.WeightedAverageCalculator` | دالة |
| `مكتبة_كور_وقت_سبليتير_ماناجير_ويغتيد_متوسط_كالكولاتور_كومبوت` | `cogniweave.core.time_splitter.manager.WeightedAverageCalculator.compute` | دالة |
| `مكتبة_كويكستارت_إنشاء_اجينت` | `cogniweave.quickstart.create_agent` | دالة |
| `مكتبة_كويكستارت_إنشاء_تشات` | `cogniweave.quickstart.create_chat` | دالة |
| `مكتبة_كويكستارت_إنشاء_فيكتور_ستور` | `cogniweave.quickstart.create_vector_store` | دالة |
| `مكتبة_كويكستارت_إنشاء_هيستوري_ستور` | `cogniweave.quickstart.create_history_store` | دالة |
| `مكتبة_كويكستارت_إنشاء_يمبيدينجس` | `cogniweave.quickstart.create_embeddings` | دالة |
| `مكتبة_كويكستارت_بويلد_بيبيلين` | `cogniweave.quickstart.build_pipeline` | دالة |
| `مكتبة_لمس_أساس_افتح_AI_يمبيدينجس` | `cogniweave.llms.base.OpenAIEmbeddings` | دالة |
| `مكتبة_لمس_أساس_افتح_AI_يمبيدينجس_فاليدات_ينفيرونمينت` | `cogniweave.llms.base.OpenAIEmbeddings.validate_environment` | دالة |
| `مكتبة_لمس_أساس_تشات_افتح_AI` | `cogniweave.llms.base.ChatOpenAI` | دالة |
| `مكتبة_لمس_أساس_تشات_افتح_AI_فاليدات_ينفيرونمينت` | `cogniweave.llms.base.ChatOpenAI.validate_environment` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس` | `cogniweave.llms.chat.AgentBase` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس_استريم` | `cogniweave.llms.chat.AgentBase.astream` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس_بويلد_سلسلة_يف_نيديد` | `cogniweave.llms.chat.AgentBase.build_chain_if_needed` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس_تدفق` | `cogniweave.llms.chat.AgentBase.stream` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس_ينفوك` | `cogniweave.llms.chat.AgentBase.ainvoke` | دالة |
| `مكتبة_لمس_تشات_اجينت_أساس_ينفوك_2` | `cogniweave.llms.chat.AgentBase.invoke` | دالة |
| `مكتبة_لمس_تشات_بيدانتيك_سينجل_تورن_تشات` | `cogniweave.llms.chat.PydanticSingleTurnChat` | دالة |
| `مكتبة_لمس_تشات_بيدانتيك_سينجل_تورن_تشات_بويلد_باوند_يف_نيديد` | `cogniweave.llms.chat.PydanticSingleTurnChat.build_bound_if_needed` | دالة |
| `مكتبة_لمس_تشات_بيدانتيك_سينجل_تورن_تشات_ليتيرال_زه_ين_كونتيكست_تاجس` | `cogniweave.llms.chat.PydanticSingleTurnChat[Literal['zh', 'en'], ContextTags]` | دالة |
| `مكتبة_لمس_تشات_بيدانتيك_سينجل_تورن_تشات_ليتيرال_زه_ين_كونفيرساتيون_نهاية_نتيجة` | `cogniweave.llms.chat.PydanticSingleTurnChat[Literal['zh', 'en'], ConversationEndResult]` | دالة |
| `مكتبة_لمس_تشات_بيدانتيك_سينجل_تورن_تشات_ليتيرال_زه_ين_لونج_تيرم_اوتبوت` | `cogniweave.llms.chat.PydanticSingleTurnChat[Literal['zh', 'en'], LongTermOutput]` | دالة |
| `مكتبة_لمس_تشات_جسون_سينجل_تورن_تشات` | `cogniweave.llms.chat.JsonSingleTurnChat` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس` | `cogniweave.llms.chat.SingleTurnChatBase` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_استريم` | `cogniweave.llms.chat.SingleTurnChatBase.astream` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_بويلد_باوند_يف_نيديد` | `cogniweave.llms.chat.SingleTurnChatBase.build_bound_if_needed` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_تدفق` | `cogniweave.llms.chat.SingleTurnChatBase.stream` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_سوبورت_لانج_نوع_بيدانتيك_اوتبوت` | `cogniweave.llms.chat.SingleTurnChatBase[~SupportLangType, +PydanticOutput]` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_سوبورت_لانج_نوع_قاموس_أي_أي` | `cogniweave.llms.chat.SingleTurnChatBase[~SupportLangType, dict[Any, Any]]` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_سوبورت_لانج_نوع_نص` | `cogniweave.llms.chat.SingleTurnChatBase[~SupportLangType, str]` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_ينفوك` | `cogniweave.llms.chat.SingleTurnChatBase.ainvoke` | دالة |
| `مكتبة_لمس_تشات_سينجل_تورن_تشات_أساس_ينفوك_2` | `cogniweave.llms.chat.SingleTurnChatBase.invoke` | دالة |
| `مكتبة_لمس_تشات_نص_سينجل_تورن_تشات` | `cogniweave.llms.chat.StringSingleTurnChat` | دالة |
| `مكتبة_لمس_تشات_نص_سينجل_تورن_تشات_ليتيرال_زه_ين` | `cogniweave.llms.chat.StringSingleTurnChat[Literal['zh', 'en']]` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور` | `cogniweave.history_stores.base.BaseHistoryStore` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.add_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.add_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_سيسيون_اسم` | `cogniweave.history_stores.base.BaseHistoryStore.add_session_name` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_شورت_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.add_short_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_لونج_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.add_long_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_أضف_ميساجيس` | `cogniweave.history_stores.base.BaseHistoryStore.add_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_تيميستامب` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_timestamp` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_هيستوري` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_history` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_هيستوريس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_بلوك_هيستوريس_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_block_histories_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_اسم` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_name` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_بلوك_يدس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_block_ids` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_بلوك_يدس_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_block_ids_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_هيستوري` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_history` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_سيسيون_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.aget_session_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_شورت_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.aget_short_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اجيت_لونج_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.aget_long_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_بلوك` | `cogniweave.history_stores.base.BaseHistoryStore.delete_block` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.delete_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_بلوكس` | `cogniweave.history_stores.base.BaseHistoryStore.delete_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_سيسيون` | `cogniweave.history_stores.base.BaseHistoryStore.delete_session` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.delete_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_سيسيون_بلوكس` | `cogniweave.history_stores.base.BaseHistoryStore.delete_session_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_احذف_سيسيون_هيستوريس` | `cogniweave.history_stores.base.BaseHistoryStore.delete_session_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_سيسيون_اسم` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_session_name` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_شورت_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_short_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_لونج_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_long_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اد_ميساجيس` | `cogniweave.history_stores.base.BaseHistoryStore.aadd_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_بلوك` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_block` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_بلوكس` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_سيسيون` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_session` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_سيسيون_بلوكس` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_session_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_اديليت_سيسيون_هيستوريس` | `cogniweave.history_stores.base.BaseHistoryStore.adelete_session_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_تيميستامب` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_timestamp` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_هيستوري` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_history` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_هيستوريس` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_بلوك_هيستوريس_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.get_block_histories_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_اتريبوتيس` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_attributes` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_اسم` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_name` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_بلوك_يدس` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_block_ids` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_بلوك_يدس_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_block_ids_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_هيستوري` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_history` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_سيسيون_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.base.BaseHistoryStore.get_session_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_شورت_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.get_short_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_جلب_لونج_ميموري` | `cogniweave.history_stores.base.BaseHistoryStore.get_long_memory` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_أساس_هيستوري_ستور_موديل_بوست_ينيت` | `cogniweave.history_stores.base.BaseHistoryStore.model_post_init` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_بلوك_اتريبوت_بيانات` | `cogniweave.history_stores.base.BlockAttributeData` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_جلب_تاريخ_ووقت_فروم_تيميستامب` | `cogniweave.history_stores.base.get_datetime_from_timestamp` | دالة |
| `مكتبة_هيستوري_ستوريس_أساس_وسير_اتريبوت_بيانات` | `cogniweave.history_stores.base.UserAttributeData` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_أضف_ميساجيس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.add_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اجيت_بلوك_تيميستامب` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aget_block_timestamp` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اجيت_بلوك_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aget_block_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اجيت_بلوك_هيستوريس_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aget_block_histories_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اجيت_سيسيون_بلوك_يدس_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aget_session_block_ids_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اجيت_سيسيون_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aget_session_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_احذف_بلوك` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.delete_block` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_احذف_سيسيون` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.delete_session` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_احذف_سيسيون_بلوكس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.delete_session_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_احذف_سيسيون_هيستوريس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.delete_session_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اد_ميساجيس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.aadd_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اديليت_بلوك` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.adelete_block` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اديليت_سيسيون` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.adelete_session` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اديليت_سيسيون_بلوكس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.adelete_session_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_اديليت_سيسيون_هيستوريس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.adelete_session_histories` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_جلب_بلوك_تيميستامب` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.get_block_timestamp` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_جلب_بلوك_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.get_block_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_جلب_بلوك_هيستوريس_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.get_block_histories_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_جلب_سيسيون_بلوك_يدس_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.get_session_block_ids_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_جلب_سيسيون_هيستوري_ويث_تيميستامبس` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.get_session_history_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_ديدوبليكات_ونهاشابل` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.deduplicate_unhashable` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_أساس_هيستوري_ستور_ويث_ذاكرة_مؤقتة_موديل_بوست_ينيت` | `cogniweave.history_stores.cache.BaseHistoryStoreWithCache.model_post_init` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_سيسيون_ذاكرة_مؤقتة` | `cogniweave.history_stores.cache.SessionCache` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_سيسيون_ذاكرة_مؤقتة_أضف_ميساجيس` | `cogniweave.history_stores.cache.SessionCache.add_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_سيسيون_ذاكرة_مؤقتة_جلب_بلوك_هيستوريس_ويث_تيميستامبس` | `cogniweave.history_stores.cache.SessionCache.get_block_histories_with_timestamps` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_سيسيون_ذاكرة_مؤقتة_جلب_بلوكس` | `cogniweave.history_stores.cache.SessionCache.get_blocks` | دالة |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_سيسيون_ذاكرة_مؤقتة_جلب_ميساجيس` | `cogniweave.history_stores.cache.SessionCache.get_messages` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_أساس` | `cogniweave.history_stores.models.Base` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_تشات_بلوك` | `cogniweave.history_stores.models.ChatBlock` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_تشات_بلوك_اتريبوت` | `cogniweave.history_stores.models.ChatBlockAttribute` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_تشات_ميساج` | `cogniweave.history_stores.models.ChatMessage` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_وسير` | `cogniweave.history_stores.models.User` | دالة |
| `مكتبة_هيستوري_ستوريس_موديلس_وسير_اتريبوت` | `cogniweave.history_stores.models.UserAttribute` | دالة |
| `مكتبة_وتيلس_احذف_نوت_جيفين_بارامس` | `cogniweave.utils.remove_not_given_params` | دالة |
| `مكتبة_وتيلس_تزامن_فونك_غلاف` | `cogniweave.utils.sync_func_wrapper` | دالة |
| `مكتبة_وتيلس_تزامن_كتكس_ماناجير_غلاف` | `cogniweave.utils.sync_ctx_manager_wrapper` | دالة |
| `مكتبة_وتيلس_جلب_بروفيدير_فروم_إعداد_ور_ينف` | `cogniweave.utils.get_provider_from_config_or_env` | دالة |
| `مكتبة_وتيلس_جلب_فروم_إعداد_ور_ينف` | `cogniweave.utils.get_from_config_or_env` | دالة |
| `مكتبة_وتيلس_جلب_موديل_فروم_إعداد_ور_ينف` | `cogniweave.utils.get_model_from_config_or_env` | دالة |
| `مكتبة_وتيلس_ديب_حدّث` | `cogniweave.utils.deep_update` | دالة |
| `مكتبة_وتيلس_سطّح_استثناء_جمّع` | `cogniweave.utils.flatten_exception_group` | دالة |
| `مكتبة_وتيلس_فورمات_تاريخ_ووقت_ريلاتيف` | `cogniweave.utils.format_datetime_relative` | دالة |
| `مكتبة_إعداد_TYPE_تشيكينج` | `cogniweave.config.TYPE_CHECKING` | ثابت |
| `مكتبة_برومبت_قيم_أساس_افتراضي_برومبت_EN` | `cogniweave.prompt_values.base.DEFAULT_PROMPT_EN` | ثابت |
| `مكتبة_برومبت_قيم_أساس_افتراضي_برومبت_ZH` | `cogniweave.prompt_values.base.DEFAULT_PROMPT_ZH` | ثابت |
| `مكتبة_برومبت_قيم_افتراضي_افتراضي_برومبت_EN` | `cogniweave.prompt_values.default.DEFAULT_PROMPT_EN` | ثابت |
| `مكتبة_برومبت_قيم_افتراضي_افتراضي_برومبت_ZH` | `cogniweave.prompt_values.default.DEFAULT_PROMPT_ZH` | ثابت |
| `مكتبة_برومبتس_TYPE_تشيكينج` | `cogniweave.prompts.TYPE_CHECKING` | ثابت |
| `مكتبة_فيكتور_ستوريس_أساس_TYPE_تشيكينج` | `cogniweave.vector_stores.base.TYPE_CHECKING` | ثابت |
| `مكتبة_فيكتور_ستوريس_تاجس_TYPE_تشيكينج` | `cogniweave.vector_stores.tags.TYPE_CHECKING` | ثابت |
| `مكتبة_كلي_TYPE_تشيكينج` | `cogniweave.cli.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_TAGS_EN` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_TAGS_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_TAGS_ZH` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_TAGS_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_برومبت_EN` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_برومبت_ZH` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_PROMPT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_سوماري_EN` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_SUMMARY_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_شورت_ميموري_SHORT_TERM_ميموري_سوماري_ZH` | `cogniweave.core.prompt_values.short_memory.SHORT_TERM_MEMORY_SUMMARY_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_TAGS_EN` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_TAGS_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_TAGS_ZH` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_TAGS_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_برومبت_EN` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_برومبت_ZH` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_PROMPT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_سوماري_EN` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_SUMMARY_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_شورت_ميموري_SHORT_TERM_ميموري_سوماري_ZH` | `cogniweave.core.prompt_values.values.short_memory.SHORT_TERM_MEMORY_SUMMARY_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_برومبت_EN` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_برومبت_ZH` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_PROMPT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_حدّث_EN` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_UPDATE_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_حدّث_ZH` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_UPDATE_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_يكستراكت_EN` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_EXTRACT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_لونج_ميموري_LONG_TERM_ميموري_يكستراكت_ZH` | `cogniweave.core.prompt_values.values.long_memory.LONG_TERM_MEMORY_EXTRACT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_نهاية_ديتيكتور_END_ديتيكتور_برومبت_EN` | `cogniweave.core.prompt_values.values.end_detector.END_DETECTOR_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_قيم_نهاية_ديتيكتور_END_ديتيكتور_برومبت_ZH` | `cogniweave.core.prompt_values.values.end_detector.END_DETECTOR_PROMPT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_برومبت_EN` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_برومبت_ZH` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_PROMPT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_حدّث_EN` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_UPDATE_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_حدّث_ZH` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_UPDATE_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_يكستراكت_EN` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_EXTRACT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_لونج_ميموري_LONG_TERM_ميموري_يكستراكت_ZH` | `cogniweave.core.prompt_values.long_memory.LONG_TERM_MEMORY_EXTRACT_ZH` | ثابت |
| `مكتبة_كور_برومبت_قيم_نهاية_ديتيكتور_END_ديتيكتور_برومبت_EN` | `cogniweave.core.prompt_values.end_detector.END_DETECTOR_PROMPT_EN` | ثابت |
| `مكتبة_كور_برومبت_قيم_نهاية_ديتيكتور_END_ديتيكتور_برومبت_ZH` | `cogniweave.core.prompt_values.end_detector.END_DETECTOR_PROMPT_ZH` | ثابت |
| `مكتبة_كور_رونابليس_ميموري_ماكير_TYPE_تشيكينج` | `cogniweave.core.runnables.memory_maker.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_رونابليس_نهاية_ديتيكتور_TYPE_تشيكينج` | `cogniweave.core.runnables.end_detector.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_رونابليس_هيستوري_ستور_TYPE_تشيكينج` | `cogniweave.core.runnables.history_store.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_ميموري_ماكير_سوماري_TYPE_تشيكينج` | `cogniweave.core.memory_maker.summary.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_نهاية_ديتيكتور_TYPE_تشيكينج` | `cogniweave.core.end_detector.TYPE_CHECKING` | ثابت |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي_AUTO` | `cogniweave.core.time_splitter.manager.DensityStrategy.AUTO` | ثابت |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي_أسّي_موفينج_متوسط` | `cogniweave.core.time_splitter.manager.DensityStrategy.EXPONENTIAL_MOVING_AVERAGE` | ثابت |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي_سيمبل_موفينج_متوسط` | `cogniweave.core.time_splitter.manager.DensityStrategy.SIMPLE_MOVING_AVERAGE` | ثابت |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي_ويغتيد_موفينج_متوسط` | `cogniweave.core.time_splitter.manager.DensityStrategy.WEIGHTED_MOVING_AVERAGE` | ثابت |
| `مكتبة_كور_وقت_سبليتير_ماناجير_دينسيتي_ستراتيجي_يكسبونينتيالي_ويغتيد_موفينج_متوسط` | `cogniweave.core.time_splitter.manager.DensityStrategy.EXPONENTIALLY_WEIGHTED_MOVING_AVERAGE` | ثابت |
| `مكتبة_كويكستارت_TYPE_تشيكينج` | `cogniweave.quickstart.TYPE_CHECKING` | ثابت |
| `مكتبة_هيستوري_ستوريس_أساس_TYPE_تشيكينج` | `cogniweave.history_stores.base.TYPE_CHECKING` | ثابت |
| `مكتبة_هيستوري_ستوريس_ذاكرة_مؤقتة_TYPE_تشيكينج` | `cogniweave.history_stores.cache.TYPE_CHECKING` | ثابت |
