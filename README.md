# مكتبة ha_mcp للغة APL

مكتبة ha_mcp للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ha_mcp`.

## التثبيت

```
عمار مكتبة تحميل ha_mcp
```

أو من داخل مشروعك:

```apl
استورد ha_mcp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ha_mcp`، فلازم تكون متسطبة:

```
pip install ha-mcp
```

## الكلمات اللي بتضيفها

**175 عنصراً عربياً** (الدوال: 173، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ها_مكب_إعداد_جلب_جلوبال_سيتينجس` | `ha_mcp.config.get_global_settings` | دالة |
| `ها_مكب_إعداد_جلب_سيتينجس` | `ha_mcp.config.get_settings` | دالة |
| `ها_مكب_إعداد_سيتينجس` | `ha_mcp.config.Settings` | دالة |
| `ها_مكب_إعداد_سيتينجس_فاليدات_باكوب_هينت` | `ha_mcp.config.Settings.validate_backup_hint` | دالة |
| `ها_مكب_إعداد_سيتينجس_فاليدات_سجل_ليفيل` | `ha_mcp.config.Settings.validate_log_level` | دالة |
| `ها_مكب_إعداد_سيتينجس_فاليدات_فوزي_ثريشولد` | `ha_mcp.config.Settings.validate_fuzzy_threshold` | دالة |
| `ها_مكب_إعداد_سيتينجس_فاليدات_هوميسيستانت_توكين` | `ha_mcp.config.Settings.validate_homeassistant_token` | دالة |
| `ها_مكب_إعداد_سيتينجس_فاليدات_هوميسيستانت_ورل` | `ha_mcp.config.Settings.validate_homeassistant_url` | دالة |
| `ها_مكب_إعداد_فاليدات_سيتينجس` | `ha_mcp.config.validate_settings` | دالة |
| `ها_مكب_برومبتس_ينهانسيد_ينهانسيد_برومبتس_ميكسين` | `ha_mcp.prompts.enhanced.EnhancedPromptsMixin` | دالة |
| `ها_مكب_برومبتس_ينهانسيد_ينهانسيد_برومبتس_ميكسين_ريجيستير_ينهانسيد_برومبتس` | `ha_mcp.prompts.enhanced.EnhancedPromptsMixin.register_enhanced_prompts` | دالة |
| `ها_مكب_تولس_باكوب_إنشاء_باكوب` | `ha_mcp.tools.backup.create_backup` | دالة |
| `ها_مكب_تولس_باكوب_ريجيستير_باكوب_تولس` | `ha_mcp.tools.backup.register_backup_tools` | دالة |
| `ها_مكب_تولس_باكوب_ريستور_باكوب` | `ha_mcp.tools.backup.restore_backup` | دالة |
| `ها_مكب_تولس_تولس_إعداد_اوتوماتيونس_ريجيستير_إعداد_اوتوماتيون_تولس` | `ha_mcp.tools.tools_config_automations.register_config_automation_tools` | دالة |
| `ها_مكب_تولس_تولس_إعداد_داشبوردس_ريجيستير_إعداد_داشبورد_تولس` | `ha_mcp.tools.tools_config_dashboards.register_config_dashboard_tools` | دالة |
| `ها_مكب_تولس_تولس_إعداد_سكريبتس_ريجيستير_إعداد_سكريبت_تولس` | `ha_mcp.tools.tools_config_scripts.register_config_script_tools` | دالة |
| `ها_مكب_تولس_تولس_إعداد_هيلبيرس_ريجيستير_إعداد_هيلبير_تولس` | `ha_mcp.tools.tools_config_helpers.register_config_helper_tools` | دالة |
| `ها_مكب_تولس_تولس_سيرتش_ريجيستير_سيرتش_تولس` | `ha_mcp.tools.tools_search.register_search_tools` | دالة |
| `ها_مكب_تولس_تولس_سيرفيك_ريجيستير_سيرفيك_تولس` | `ha_mcp.tools.tools_service.register_service_tools` | دالة |
| `ها_مكب_تولس_تولس_وتيليتي_ريجيستير_وتيليتي_تولس` | `ha_mcp.tools.tools_utility.register_utility_tools` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_إنشاء_ديفيك_كونترول_تولس` | `ha_mcp.tools.device_control.create_device_control_tools` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_ديفيك_كونترول_تولس` | `ha_mcp.tools.device_control.DeviceControlTools` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_ديفيك_كونترول_تولس_بولك_ديفيك_كونترول` | `ha_mcp.tools.device_control.DeviceControlTools.bulk_device_control` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_ديفيك_كونترول_تولس_جلب_بولك_وبيراتيون_ستاتوس` | `ha_mcp.tools.device_control.DeviceControlTools.get_bulk_operation_status` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_ديفيك_كونترول_تولس_جلب_ديفيك_وبيراتيون_ستاتوس` | `ha_mcp.tools.device_control.DeviceControlTools.get_device_operation_status` | دالة |
| `ها_مكب_تولس_ديفيك_كونترول_ديفيك_كونترول_تولس_كونترول_ديفيك_سمارت` | `ha_mcp.tools.device_control.DeviceControlTools.control_device_smart` | دالة |
| `ها_مكب_تولس_ريجيستري_تولس_ريجيستري` | `ha_mcp.tools.registry.ToolsRegistry` | دالة |
| `ها_مكب_تولس_ريجيستري_تولس_ريجيستري_ريجيستير_كل_تولس` | `ha_mcp.tools.registry.ToolsRegistry.register_all_tools` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_إنشاء_سمارت_سيرتش_تولس` | `ha_mcp.tools.smart_search.create_smart_search_tools` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_سمارت_سيرتش_تولس` | `ha_mcp.tools.smart_search.SmartSearchTools` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_سمارت_سيرتش_تولس_جلب_سيستيم_وفيرفيو` | `ha_mcp.tools.smart_search.SmartSearchTools.get_system_overview` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_سمارت_سيرتش_تولس_جلب_ينتيتيس_حسب_اري` | `ha_mcp.tools.smart_search.SmartSearchTools.get_entities_by_area` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_سمارت_سيرتش_تولس_ديب_سيرتش` | `ha_mcp.tools.smart_search.SmartSearchTools.deep_search` | دالة |
| `ها_مكب_تولس_سمارت_سيرتش_سمارت_سيرتش_تولس_سمارت_ينتيتي_سيرتش` | `ha_mcp.tools.smart_search.SmartSearchTools.smart_entity_search` | دالة |
| `ها_مكب_تولس_هيلبيرس_جلب_كونيكتيد_وس_كلينت` | `ha_mcp.tools.helpers.get_connected_ws_client` | دالة |
| `ها_مكب_تولس_هيلبيرس_سجل_تول_وساج` | `ha_mcp.tools.helpers.log_tool_usage` | دالة |
| `ها_مكب_تولس_وتيل_هيلبيرس_أضف_تيميزون_ميتاداتا` | `ha_mcp.tools.util_helpers.add_timezone_metadata` | دالة |
| `ها_مكب_تولس_وتيل_هيلبيرس_بارس_جسون_بارام` | `ha_mcp.tools.util_helpers.parse_json_param` | دالة |
| `ها_مكب_تولس_وتيل_هيلبيرس_بارس_نص_قائمة_بارام` | `ha_mcp.tools.util_helpers.parse_string_list_param` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين` | `ha_mcp.tools.enhanced.EnhancedToolsMixin` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين_جلب_باراميتير_جويدانك` | `ha_mcp.tools.enhanced.EnhancedToolsMixin.get_parameter_guidance` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين_جلب_دومين_اكتيونس` | `ha_mcp.tools.enhanced.EnhancedToolsMixin.get_domain_actions` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين_جلب_دومين_معلومات` | `ha_mcp.tools.enhanced.EnhancedToolsMixin.get_domain_info` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين_جلب_دومين_ينسيغتس` | `ha_mcp.tools.enhanced.EnhancedToolsMixin.get_domain_insights` | دالة |
| `ها_مكب_تولس_ينهانسيد_ينهانسيد_تولس_ميكسين_ريجيستير_ينهانسيد_تولس` | `ha_mcp.tools.enhanced.EnhancedToolsMixin.register_enhanced_tools` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير` | `ha_mcp.server.HomeAssistantSmartMCPServer` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_أغلق` | `ha_mcp.server.HomeAssistantSmartMCPServer.close` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_استدعاء_سيرفيك` | `ha_mcp.server.HomeAssistantSmartMCPServer.call_service` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_بدء` | `ha_mcp.server.HomeAssistantSmartMCPServer.start` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_جلب_ينتيتي_حالة` | `ha_mcp.server.HomeAssistantSmartMCPServer.get_entity_state` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_جلب_ينتيتيس_حسب_اري` | `ha_mcp.server.HomeAssistantSmartMCPServer.get_entities_by_area` | دالة |
| `ها_مكب_سيرفير_هوم_اسيستانت_سمارت_MCP_سيرفير_سمارت_ينتيتي_سيرتش` | `ha_mcp.server.HomeAssistantSmartMCPServer.smart_entity_search` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_إنشاء_كلينت` | `ha_mcp.client.rest_client.create_client` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_تيست_كونيكتيون_ويث_إعداد` | `ha_mcp.client.rest_client.test_connection_with_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_API_خطأ` | `ha_mcp.client.rest_client.HomeAssistantAPIError` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_اوث_خطأ` | `ha_mcp.client.rest_client.HomeAssistantAuthError` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_خطأ` | `ha_mcp.client.rest_client.HomeAssistantError` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت` | `ha_mcp.client.rest_client.HomeAssistantClient` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_أغلق` | `ha_mcp.client.rest_client.HomeAssistantClient.close` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_احذف_اوتوماتيون_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.delete_automation_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_احذف_سكريبت_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.delete_script_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_استدعاء_سيرفيك` | `ha_mcp.client.rest_client.HomeAssistantClient.call_service` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_تشيك_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.check_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_تيست_كونيكتيون` | `ha_mcp.client.rest_client.HomeAssistantClient.test_connection` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.get_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_اوتوماتيون_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.get_automation_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_خطأ_سجل` | `ha_mcp.client.rest_client.HomeAssistantClient.get_error_log` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_ستاتيس` | `ha_mcp.client.rest_client.HomeAssistantClient.get_states` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_سكريبت_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.get_script_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_سيرفيسيس` | `ha_mcp.client.rest_client.HomeAssistantClient.get_services` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_سيستيم_هيلث` | `ha_mcp.client.rest_client.HomeAssistantClient.get_system_health` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_لوجبوك` | `ha_mcp.client.rest_client.HomeAssistantClient.get_logbook` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_هيستوري` | `ha_mcp.client.rest_client.HomeAssistantClient.get_history` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_جلب_ينتيتي_حالة` | `ha_mcp.client.rest_client.HomeAssistantClient.get_entity_state` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_ريندير_تيمبلات` | `ha_mcp.client.rest_client.HomeAssistantClient.render_template` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_سيند_ويبسوكيت_ميساج` | `ha_mcp.client.rest_client.HomeAssistantClient.send_websocket_message` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_ضبط_ينتيتي_حالة` | `ha_mcp.client.rest_client.HomeAssistantClient.set_entity_state` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_فير_يفينت` | `ha_mcp.client.rest_client.HomeAssistantClient.fire_event` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_وبسيرت_اوتوماتيون_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.upsert_automation_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كلينت_وبسيرت_سكريبت_إعداد` | `ha_mcp.client.rest_client.HomeAssistantClient.upsert_script_config` | دالة |
| `ها_مكب_كلينت_ريست_كلينت_هوم_اسيستانت_كونيكتيون_خطأ` | `ha_mcp.client.rest_client.HomeAssistantConnectionError` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_جلب_ويبسوكيت_كلينت` | `ha_mcp.client.websocket_client.get_websocket_client` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_أضف_يفينت_هاندلير` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.add_event_handler` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_احذف_يفينت_هاندلير` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.remove_event_handler` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_استدعاء_سيرفيك` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.call_service` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_بينج` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.ping` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_جلب_إعداد` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.get_config` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_جلب_التالي_ميساج_يد` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.get_next_message_id` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_جلب_ستاتيس` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.get_states` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_ديسكونيكت` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.disconnect` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_ريجيستير_بيندينج_ريسبونس` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.register_pending_response` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_ريجيستير_ريندير_تيمبلات_يفينت` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.register_render_template_event` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_سوبسكريب_يفينتس` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.subscribe_events` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_سيند_جسون_ميساج` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.send_json_message` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_سيند_كوماند` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.send_command` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_كانسيل_بيندينج_ريسبونس` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.cancel_pending_response` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_كانسيل_ريندير_تيمبلات_يفينت` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.cancel_render_template_event` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_هوم_اسيستانت_ويب_سوكيت_كلينت_كونيكت` | `ha_mcp.client.websocket_client.HomeAssistantWebSocketClient.connect` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة` | `ha_mcp.client.websocket_client.WebSocketConnectionState` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_أضف_يفينت_هاندلير` | `ha_mcp.client.websocket_client.WebSocketConnectionState.add_event_handler` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_احذف_يفينت_هاندلير` | `ha_mcp.client.websocket_client.WebSocketConnectionState.remove_event_handler` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_استهلك_اوث_ميساج` | `ha_mcp.client.websocket_client.WebSocketConnectionState.consume_auth_message` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_التالي_ميساج_يد` | `ha_mcp.client.websocket_client.WebSocketConnectionState.next_message_id` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_جلب_يفينت_هاندليرس` | `ha_mcp.client.websocket_client.WebSocketConnectionState.get_event_handlers` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ريجيستير_بيندينج_ريكويست` | `ha_mcp.client.websocket_client.WebSocketConnectionState.register_pending_request` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ريجيستير_ريندير_تيمبلات_يفينت` | `ha_mcp.client.websocket_client.WebSocketConnectionState.register_render_template_event` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ريسولف_بيندينج_ريكويست` | `ha_mcp.client.websocket_client.WebSocketConnectionState.resolve_pending_request` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ريسولف_ريندير_تيمبلات_يفينت` | `ha_mcp.client.websocket_client.WebSocketConnectionState.resolve_render_template_event` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ريسيت_كونيكتيون` | `ha_mcp.client.websocket_client.WebSocketConnectionState.reset_connection` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_ستور_اوث_ميساج` | `ha_mcp.client.websocket_client.WebSocketConnectionState.store_auth_message` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_كانسيل_بيندينج_ريكويست` | `ha_mcp.client.websocket_client.WebSocketConnectionState.cancel_pending_request` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_كانسيل_ريندير_تيمبلات_يفينت` | `ha_mcp.client.websocket_client.WebSocketConnectionState.cancel_render_template_event` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_مارك_اوثينتيكاتيد` | `ha_mcp.client.websocket_client.WebSocketConnectionState.mark_authenticated` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_مارك_ديسكونيكتيد` | `ha_mcp.client.websocket_client.WebSocketConnectionState.mark_disconnected` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_كونيكتيون_حالة_مارك_كونيكتيد` | `ha_mcp.client.websocket_client.WebSocketConnectionState.mark_connected` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_ماناجير` | `ha_mcp.client.websocket_client.WebSocketManager` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_ماناجير_جلب_كلينت` | `ha_mcp.client.websocket_client.WebSocketManager.get_client` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_ماناجير_ديسكونيكت` | `ha_mcp.client.websocket_client.WebSocketManager.disconnect` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_كلينت_ويب_سوكيت_ماناجير_كونفيجور` | `ha_mcp.client.websocket_client.WebSocketManager.configure` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_إيقاف_ويبسوكيت_ليستينير` | `ha_mcp.client.websocket_listener.stop_websocket_listener` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_بدء_ويبسوكيت_ليستينير` | `ha_mcp.client.websocket_listener.start_websocket_listener` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_جلب_ليستينير_ستاتوس` | `ha_mcp.client.websocket_listener.get_listener_status` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_جلب_ليستينير_سيرفيك` | `ha_mcp.client.websocket_listener.get_listener_service` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_كونتيكست_ماناجير` | `ha_mcp.client.websocket_listener.WebSocketContextManager` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_ليستينير_سيرفيك` | `ha_mcp.client.websocket_listener.WebSocketListenerService` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_ليستينير_سيرفيك_إيقاف` | `ha_mcp.client.websocket_listener.WebSocketListenerService.stop` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_ليستينير_سيرفيك_بدء` | `ha_mcp.client.websocket_listener.WebSocketListenerService.start` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_ليستينير_سيرفيك_جلب_ستاتوس` | `ha_mcp.client.websocket_listener.WebSocketListenerService.get_status` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويب_سوكيت_ليستينير_سيرفيك_فورك_ريكونيكت` | `ha_mcp.client.websocket_listener.WebSocketListenerService.force_reconnect` | دالة |
| `ها_مكب_كلينت_ويبسوكيت_ليستينير_ويبسوكيت_ليستينير_كونتيكست` | `ha_mcp.client.websocket_listener.websocket_listener_context` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_افتراضي_هاندلير` | `ha_mcp.utils.domain_handlers.get_default_handler` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_دومين_ديسكريبتيون` | `ha_mcp.utils.domain_handlers.get_domain_description` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_دومين_كابابيليتيس` | `ha_mcp.utils.domain_handlers.get_domain_capabilities` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_دومين_هاندلير` | `ha_mcp.utils.domain_handlers.get_domain_handler` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_سوجيستيد_باراميتيرس` | `ha_mcp.utils.domain_handlers.get_suggested_parameters` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_كل_سينسور_دومينس` | `ha_mcp.utils.domain_handlers.get_all_sensor_domains` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_جلب_كل_كونترولابل_دومينس` | `ha_mcp.utils.domain_handlers.get_all_controllable_domains` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_فاليدات_اكتيون_فور_دومين` | `ha_mcp.utils.domain_handlers.validate_action_for_domain` | دالة |
| `ها_مكب_وتيلس_دومين_هاندليرس_هل_سيكوريتي_سينسيتيف_دومين` | `ha_mcp.utils.domain_handlers.is_security_sensitive_domain` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_إنشاء_فوزي_سيرتشير` | `ha_mcp.utils.fuzzy_search.create_fuzzy_searcher` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_فوزي_ينتيتي_سيرتشير` | `ha_mcp.utils.fuzzy_search.FuzzyEntitySearcher` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_فوزي_ينتيتي_سيرتشير_جلب_سمارت_سوجيستيونس` | `ha_mcp.utils.fuzzy_search.FuzzyEntitySearcher.get_smart_suggestions` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_فوزي_ينتيتي_سيرتشير_سيرتش_حسب_اري` | `ha_mcp.utils.fuzzy_search.FuzzyEntitySearcher.search_by_area` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_فوزي_ينتيتي_سيرتشير_سيرتش_ينتيتيس` | `ha_mcp.utils.fuzzy_search.FuzzyEntitySearcher.search_entities` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_كالكولات_بارتيال_راتيو` | `ha_mcp.utils.fuzzy_search.calculate_partial_ratio` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_كالكولات_توكين_رتّب_راتيو` | `ha_mcp.utils.fuzzy_search.calculate_token_sort_ratio` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_كالكولات_راتيو` | `ha_mcp.utils.fuzzy_search.calculate_ratio` | دالة |
| `ها_مكب_وتيلس_فوزي_سيرتش_يكستراكت_بيست_مطابقات` | `ha_mcp.utils.fuzzy_search.extract_best_matches` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_جلب_بيندينج_وبيراتيونس` | `ha_mcp.utils.operation_manager.get_pending_operations` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_جلب_وبيراتيون_فروم_ميموري` | `ha_mcp.utils.operation_manager.get_operation_from_memory` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_جلب_وبيراتيون_ماناجير` | `ha_mcp.utils.operation_manager.get_operation_manager` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_حدّث_بيندينج_وبيراتيونس` | `ha_mcp.utils.operation_manager.update_pending_operations` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_ديفيك_وبيراتيون` | `ha_mcp.utils.operation_manager.DeviceOperation` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_ستور_بيندينج_وبيراتيون` | `ha_mcp.utils.operation_manager.store_pending_operation` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ستاتوس` | `ha_mcp.utils.operation_manager.OperationStatus` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير` | `ha_mcp.utils.operation_manager.OperationManager` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_إنشاء_وبيراتيون` | `ha_mcp.utils.operation_manager.OperationManager.create_operation` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_بروسيس_حالة_تشانج` | `ha_mcp.utils.operation_manager.OperationManager.process_state_change` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_جلب_بيندينج_وبيراتيونس_فور_ينتيتي` | `ha_mcp.utils.operation_manager.OperationManager.get_pending_operations_for_entity` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_جلب_وبيراتيون` | `ha_mcp.utils.operation_manager.OperationManager.get_operation` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_جلب_وبيراتيونس_سوماري` | `ha_mcp.utils.operation_manager.OperationManager.get_operations_summary` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_حدّث_وبيراتيون_ستاتوس` | `ha_mcp.utils.operation_manager.OperationManager.update_operation_status` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_كانسيل_وبيراتيون` | `ha_mcp.utils.operation_manager.OperationManager.cancel_operation` | دالة |
| `ها_مكب_وتيلس_وبيراتيون_ماناجير_وبيراتيون_ماناجير_كلينوب_منتهي_وبيراتيونس` | `ha_mcp.utils.operation_manager.OperationManager.cleanup_expired_operations` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_تول_وساج_سجل` | `ha_mcp.utils.usage_logger.ToolUsageLog` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_جلب_وساج_لوجير` | `ha_mcp.utils.usage_logger.get_usage_logger` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_سجل_تول_استدعاء` | `ha_mcp.utils.usage_logger.log_tool_call` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_شوتدون_وساج_لوجير` | `ha_mcp.utils.usage_logger.shutdown_usage_logger` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_وساج_لوجير` | `ha_mcp.utils.usage_logger.UsageLogger` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_وساج_لوجير_سجل_تول_وساج` | `ha_mcp.utils.usage_logger.UsageLogger.log_tool_usage` | دالة |
| `ها_مكب_وتيلس_وساج_لوجير_وساج_لوجير_شوتدون` | `ha_mcp.utils.usage_logger.UsageLogger.shutdown` | دالة |
| `ها_مكب_تولس_باكوب_TYPE_تشيكينج` | `ha_mcp.tools.backup.TYPE_CHECKING` | ثابت |
| `ها_مكب_تولس_تولس_إعداد_داشبوردس_CARD_DOCS_BASE_URL` | `ha_mcp.tools.tools_config_dashboards.CARD_DOCS_BASE_URL` | ثابت |
