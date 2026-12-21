# Test Report

*Report generated on 21-Dec-2026 at 18:49:47 by [pytest-md]*

[pytest-md]: https://github.com/hackebrot/pytest-md

## Summary

65 tests ran in 200.41 seconds

- 5 failed
- 58 passed
- 2 skipped

## 5 failed

### test_chaining_geocode_distance.py

`test_chaining_geocode_distance` 1.83s

```
test_chaining_geocode_distance.py:17: in test_chaining_geocode_distance
    assert TOOL_GEOCODE in tool_names_called, f"{TOOL_GEOCODE} tool was not called"
E   AssertionError: geocode tool was not called
E   assert 'geocode' in {'distance'}
```

### test_count_lycees_2km_chateau_vincennes.py

`test_count_lycees_2km_chateau_vincennes` 8.41s

```
test_count_lycees_2km_chateau_vincennes.py:35: in test_count_lycees_2km_chateau_vincennes
    assert fragment.lower() in message_text, f"Expected fragment not found in response: {fragment}"
E   AssertionError: Expected fragment not found in response: 14
E   assert '14' in "content='il y a **17 lycées** situés à moins de 2 km du château de vincennes.' additional_kwargs={} response_metadata={'token_usage': {'prompt_tokens': 46089, 'total_tokens': 46113, 'completion_tokens': 24, 'prompt_tokens_details': {'cached_tokens': 45952}, 'completion_tokens_details': {'reasoning_tokens': 0}, 'service_tier': 'standard'}, 'model_name': 'mistral-small-latest', 'model': 'mistral-small-latest', 'finish_reason': 'stop', 'model_provider': 'mistralai'} id='lc_run--01a299b7-f21e-75b2-9c8b-293ba1b5bfd0-0' tool_calls=[] invalid_tool_calls=[] usage_metadata={'input_tokens': 46089, 'output_tokens': 24, 'total_tokens': 46113}"
E    +  where '14' = <built-in method lower of str object at 0x795000381200>()
E    +    where <built-in method lower of str object at 0x795000381200> = '14'.lower
```

### test_highest_batiment_bbox_chateau_vincennes.py

`test_highest_batiment_bbox_chateau_vincennes` 7.19s

```
test_highest_batiment_bbox_chateau_vincennes.py:52: in test_highest_batiment_bbox_chateau_vincennes
    assert fragment.lower() in message_text, f"Expected fragment not found in response: {fragment}"
E   AssertionError: Expected fragment not found in response: donjon
E   assert 'donjon' in 'content="le bâtiment le plus haut dans la boîte englobante (ouest 2.432, sud 48.841, est 2.438, nord 48.845) autour du château de vincennes est un bâtiment de nature **indifférenciée** (identifiant `batiment0000000241617588`), mais sa hauteur n\'est pas renseignée dans les données disponibles. aucun bâtiment ou construction ponctuelle avec une hauteur connue n\'est présent dans cette zone." additional_kwargs={} response_metadata={\'token_usage\': {\'prompt_tokens\': 25151, \'total_tokens\': 25271, \'completion_tokens\': 120, \'prompt_tokens_details\': {\'cached_tokens\': 24960}, \'completion_tokens_details\': {\'reasoning_tokens\': 0}, \'service_tier\': \'standard\'}, \'model_name\': \'mistral-small-latest\', \'model\': \'mistral-small-latest\', \'finish_reason\': \'stop\', \'model_provider\': \'mistralai\'} id=\'lc_run--01a299b8-65e4-75f3-8a34-0083c056cd34-0\' tool_calls=[] invalid_tool_calls=[] usage_metadata={\'input_tokens\': 25151, \'output_tokens\': 120, \'total_tokens\': 25271}'
E    +  where 'donjon' = <built-in method lower of str object at 0x7950003af2d0>()
E    +    where <built-in method lower of str object at 0x7950003af2d0> = 'donjon'.lower
```

### test_map_commune_saint_mande.py

`test_map_commune_saint_mande` 6.33s

```
test_map_commune_saint_mande.py:31: in test_map_commune_saint_mande
    assert tool_name in tool_names_called, f"{tool_name} tool was not called"
E   AssertionError: adminexpress tool was not called
E   assert 'adminexpress' in {'geocode', 'gpf_describe_type', 'gpf_get_feature_by_id', 'gpf_get_feature_by_id_layer', 'gpf_get_features', 'gpf_search_types', ...}
```

### test_nearest_lycee_chateau_vincennes.py

`test_nearest_lycee_chateau_vincennes` 8.47s

```
test_nearest_lycee_chateau_vincennes.py:40: in test_nearest_lycee_chateau_vincennes
    assert any(
E   AssertionError: Expected dwithin_point_filter from the château with spatial_extras containing distance_to_filter_center, got [{'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['cleabs', 'toponyme', 'nature', 'nature_detaillee'], 'where': [{'property': 'nature', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.435792, 'lat': 48.842681, 'distance_m': 2000}, 'limit': 20, 'order_by': [{'property': 'toponyme', 'direction': 'asc'}]}]
E   assert False
E    +  where False = any(<generator object test_nearest_lycee_chateau_vincennes.<locals>.<genexpr> at 0x794fff9866b0>)
```

## 58 passed

### test_adminexpress.py

`test_adminexpress` 1.87s

### test_altitude.py

`test_altitude` 1.40s

### test_area_lac_daumesnil.py

`test_area_lac_daumesnil` 9.55s

### test_assiette_sup.py

`test_assiette_sup` 14.27s

### test_cadastre.py

`test_cadastre` 5.42s

### test_chaining_cadastre_urbanisme.py

`test_chaining_geocode_cadastre_urbanisme` 10.69s

### test_chaining_discovery.py

`test_chaining_discovery` 17.67s

### test_chaining_geocode_adminexpress.py

`test_chaining_geocode_adminexpress` 2.21s

### test_chaining_geocode_altitude.py

`test_chaining_geocode_altitude` 2.15s

### test_chaining_geocode_assiette_sup.py

`test_chaining_geocode_assiette_sup` 10.13s

### test_count_batiment_30m_angouleme.py

`test_count_batiment_30m_angouleme` 6.09s

### test_count_batiment_bbox_chateau_vincennes.py

`test_count_batiment_bbox_chateau_vincennes` 3.17s

### test_count_batiment_saint_mande.py

`test_count_batiment_saint_mande` 8.86s

### test_count_lycees_15min_mairie_saint_mande.py

`test_count_lycees_15min_mairie_saint_mande` 7.93s

### test_describe_type.py

`test_describe_type` 7.85s

### test_france_capital.py

`test_agent_creation_call_and_paris_in_response` 0.42s

### test_geocode.py

`test_geocode` 1.22s

### test_geocode_address_not_found.py

`test_geocode_address_not_found` 1.16s

### test_get_feature_by_id.py

`test_get_feature_by_id` 2.10s

### test_get_features.py

`test_get_features` 7.03s

### test_hauteur_tour_montparnasse.py

`test_hauteur_tour_montparnasse` 2.99s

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

### test_map_lycees_2km_chateau_vincennes.py

`test_map_lycees_2km_chateau_vincennes` 12.34s

### test_search_batiment.py

`test_search_batiment` 2.92s

### test_search_ecoles.py

`test_search_ecoles` 13.62s

### test_tools_discovery.py

`test_all_tools_exposed` 0.00s

### test_urbanisme.py

`test_urbanisme` 14.28s

## 2 skipped

### test_count_batiment_vendee.py

`test_count_batiment_vendee` 0.00s

### test_mcp_concurrency.py

`test_concurrent_tool_calls_are_not_crossed` 0.00s
