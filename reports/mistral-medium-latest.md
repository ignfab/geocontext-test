# Test Report

*Report generated on 21-Dec-2026 at 18:54:11 by [pytest-md]*

[pytest-md]: https://github.com/hackebrot/pytest-md

## Summary

65 tests ran in 260.82 seconds

- 1 failed
- 62 passed
- 2 skipped

## 1 failed

### test_highest_batiment_bbox_chateau_vincennes.py

`test_highest_batiment_bbox_chateau_vincennes` 16.13s

```
test_highest_batiment_bbox_chateau_vincennes.py:52: in test_highest_batiment_bbox_chateau_vincennes
    assert fragment.lower() in message_text, f"Expected fragment not found in response: {fragment}"
E   AssertionError: Expected fragment not found in response: donjon
E   assert 'donjon' in 'content="le bâtiment le plus haut dans la boîte englobante autour du château de vincennes est celui avec l\'identifiant **`batiment0000000241617635`** et une **hauteur de 26.9 mètres**." additional_kwargs={} response_metadata={\'token_usage\': {\'prompt_tokens\': 20478, \'total_tokens\': 20540, \'completion_tokens\': 62, \'prompt_tokens_details\': {\'cached_tokens\': 18944}, \'completion_tokens_details\': {\'reasoning_tokens\': 0}, \'service_tier\': \'standard\'}, \'model_name\': \'mistral-medium-latest\', \'model\': \'mistral-medium-latest\', \'finish_reason\': \'stop\', \'model_provider\': \'mistralai\'} id=\'lc_run--01a299bc-2157-76e0-9792-6df5152d745d-0\' tool_calls=[] invalid_tool_calls=[] usage_metadata={\'input_tokens\': 20478, \'output_tokens\': 62, \'total_tokens\': 20540}'
E    +  where 'donjon' = <built-in method lower of str object at 0x7fd95d2deca0>()
E    +    where <built-in method lower of str object at 0x7fd95d2deca0> = 'donjon'.lower
```

## 62 passed

### test_adminexpress.py

`test_adminexpress` 3.82s

### test_altitude.py

`test_altitude` 1.58s

### test_area_lac_daumesnil.py

`test_area_lac_daumesnil` 8.13s

### test_assiette_sup.py

`test_assiette_sup` 33.45s

### test_cadastre.py

`test_cadastre` 4.10s

### test_chaining_cadastre_urbanisme.py

`test_chaining_geocode_cadastre_urbanisme` 8.36s

### test_chaining_discovery.py

`test_chaining_discovery` 8.17s

### test_chaining_geocode_adminexpress.py

`test_chaining_geocode_adminexpress` 2.81s

### test_chaining_geocode_altitude.py

`test_chaining_geocode_altitude` 2.36s

### test_chaining_geocode_assiette_sup.py

`test_chaining_geocode_assiette_sup` 20.11s

### test_chaining_geocode_distance.py

`test_chaining_geocode_distance` 3.80s

### test_count_batiment_30m_angouleme.py

`test_count_batiment_30m_angouleme` 10.00s

### test_count_batiment_bbox_chateau_vincennes.py

`test_count_batiment_bbox_chateau_vincennes` 3.45s

### test_count_batiment_saint_mande.py

`test_count_batiment_saint_mande` 4.95s

### test_count_lycees_15min_mairie_saint_mande.py

`test_count_lycees_15min_mairie_saint_mande` 12.07s

### test_count_lycees_2km_chateau_vincennes.py

`test_count_lycees_2km_chateau_vincennes` 11.99s

### test_describe_type.py

`test_describe_type` 9.24s

### test_france_capital.py

`test_agent_creation_call_and_paris_in_response` 0.59s

### test_geocode.py

`test_geocode` 1.73s

### test_geocode_address_not_found.py

`test_geocode_address_not_found` 1.62s

### test_get_feature_by_id.py

`test_get_feature_by_id` 1.95s

### test_get_features.py

`test_get_features` 12.13s

### test_hauteur_tour_montparnasse.py

`test_hauteur_tour_montparnasse` 8.55s

### test_helpers.py

`TestExtractNumbers.test_extract_integers` 0.00s

`TestExtractNumbers.test_extract_floats` 0.00s

`TestExtractNumbers.test_extract_mixed_numbers` 0.00s

`TestExtractNumbers.test_no_numbers` 0.00s

`TestExtractNumbers.test_empty_string` 0.00s

`TestGetJsonFromUrl.test_download_json` 0.01s

`TestGetMcpServersPath.test_explicit_path` 0.00s

`TestGetMcpServersPath.test_env_var_path` 0.00s

`TestGetMcpServersPath.test_default_path` 0.00s

`TestGetMcpServersPath.test_explicit_overrides_env` 0.00s

`TestGetMcpServersPath.test_env_overrides_default` 0.00s

`TestLoadMcpServers.test_load_valid_config` 0.00s

`TestLoadMcpServers.test_load_default_config` 0.00s

`TestLoadMcpServers.test_load_http_transport_config` 0.00s

`TestLoadMcpServers.test_file_not_found` 0.00s

`TestLoadMcpServers.test_invalid_json` 0.00s

`TestLoadMcpServers.test_missing_servers_key` 0.00s

`TestLoadMcpServers.test_servers_not_dict` 0.00s

`TestLoadMcpServers.test_empty_servers` 0.00s

`TestLoadMcpServers.test_server_config_not_dict` 0.00s

`TestLoadMcpServers.test_http_transport_requires_url` 0.00s

`TestLoadMcpServers.test_stdio_transport_requires_command` 0.00s

`TestLoadMcpServers.test_invalid_transport` 0.00s

`TestLoadMcpServers.test_proxy_variables_injected` 0.00s

`TestLoadMcpServers.test_existing_env_is_preserved` 0.00s

`TestLoadMcpServers.test_runtime_env_overrides_json_env` 0.00s

`TestLoadMcpServers.test_multiple_servers` 0.00s

`TestSlugify.test_drops_provider_prefix` 0.00s

`TestSlugify.test_replaces_remaining_separators` 0.00s

`TestSlugify.test_without_prefix` 0.00s

`TestWriteAgentTrace.test_write_trace` 0.00s

`TestWriteAgentTrace.test_no_result_writes_nothing` 0.00s

### test_map_commune_saint_mande.py

`test_map_commune_saint_mande` 6.56s

### test_map_lycees_2km_chateau_vincennes.py

`test_map_lycees_2km_chateau_vincennes` 18.32s

### test_nearest_lycee_chateau_vincennes.py

`test_nearest_lycee_chateau_vincennes` 14.42s

### test_search_batiment.py

`test_search_batiment` 5.32s

### test_search_ecoles.py

`test_search_ecoles` 15.32s

### test_tools_discovery.py

`test_all_tools_exposed` 0.00s

### test_urbanisme.py

`test_urbanisme` 9.00s

## 2 skipped

### test_count_batiment_vendee.py

`test_count_batiment_vendee` 0.00s

### test_mcp_concurrency.py

`test_concurrent_tool_calls_are_not_crossed` 0.00s
