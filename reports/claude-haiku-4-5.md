# Test Report

*Report generated on 21-Dec-2026 at 15:01:46 by [pytest-md]*

[pytest-md]: https://github.com/hackebrot/pytest-md

## Summary

65 tests ran in 235.49 seconds

- 1 failed
- 62 passed
- 2 skipped

## 1 failed

### test_count_lycees_2km_chateau_vincennes.py

`test_count_lycees_2km_chateau_vincennes` 13.20s

```
test_count_lycees_2km_chateau_vincennes.py:29: in test_count_lycees_2km_chateau_vincennes
    assert tool_name in tool_names_called, f"{tool_name} tool was not called"
E   AssertionError: gpf_count_features tool was not called
E   assert 'gpf_count_features' in {'geocode', 'gpf_describe_type', 'gpf_get_features', 'gpf_search_types'}
```

## 62 passed

### test_adminexpress.py

`test_adminexpress` 3.16s

### test_altitude.py

`test_altitude` 2.07s

### test_area_lac_daumesnil.py

`test_area_lac_daumesnil` 8.29s

### test_assiette_sup.py

`test_assiette_sup` 7.66s

### test_cadastre.py

`test_cadastre` 4.67s

### test_chaining_cadastre_urbanisme.py

`test_chaining_geocode_cadastre_urbanisme` 8.32s

### test_chaining_discovery.py

`test_chaining_discovery` 8.94s

### test_chaining_geocode_adminexpress.py

`test_chaining_geocode_adminexpress` 4.65s

### test_chaining_geocode_altitude.py

`test_chaining_geocode_altitude` 4.75s

### test_chaining_geocode_assiette_sup.py

`test_chaining_geocode_assiette_sup` 7.29s

### test_chaining_geocode_distance.py

`test_chaining_geocode_distance` 4.70s

### test_count_batiment_30m_angouleme.py

`test_count_batiment_30m_angouleme` 24.86s

### test_count_batiment_bbox_chateau_vincennes.py

`test_count_batiment_bbox_chateau_vincennes` 4.96s

### test_count_batiment_saint_mande.py

`test_count_batiment_saint_mande` 8.33s

### test_count_lycees_15min_mairie_saint_mande.py

`test_count_lycees_15min_mairie_saint_mande` 10.03s

### test_describe_type.py

`test_describe_type` 9.55s

### test_france_capital.py

`test_agent_creation_call_and_paris_in_response` 1.87s

### test_geocode.py

`test_geocode` 2.54s

### test_geocode_address_not_found.py

`test_geocode_address_not_found` 2.57s

### test_get_feature_by_id.py

`test_get_feature_by_id` 3.80s

### test_get_features.py

`test_get_features` 12.27s

### test_hauteur_tour_montparnasse.py

`test_hauteur_tour_montparnasse` 7.46s

### test_helpers.py

`TestExtractNumbers.test_extract_integers` 0.00s

`TestExtractNumbers.test_extract_floats` 0.00s

`TestExtractNumbers.test_extract_mixed_numbers` 0.00s

`TestExtractNumbers.test_no_numbers` 0.00s

`TestExtractNumbers.test_empty_string` 0.00s

`TestGetJsonFromUrl.test_download_json` 0.00s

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

### test_highest_batiment_bbox_chateau_vincennes.py

`test_highest_batiment_bbox_chateau_vincennes` 10.39s

### test_map_commune_saint_mande.py

`test_map_commune_saint_mande` 8.16s

### test_map_lycees_2km_chateau_vincennes.py

`test_map_lycees_2km_chateau_vincennes` 13.98s

### test_nearest_lycee_chateau_vincennes.py

`test_nearest_lycee_chateau_vincennes` 16.31s

### test_search_batiment.py

`test_search_batiment` 6.50s

### test_search_ecoles.py

`test_search_ecoles` 4.22s

### test_tools_discovery.py

`test_all_tools_exposed` 0.00s

### test_urbanisme.py

`test_urbanisme` 8.43s

## 2 skipped

### test_count_batiment_vendee.py

`test_count_batiment_vendee` 0.00s

### test_mcp_concurrency.py

`test_concurrent_tool_calls_are_not_crossed` 0.00s
