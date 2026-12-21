# Test Report

*Report generated on 21-Dec-2026 at 18:46:24 by [pytest-md]*

[pytest-md]: https://github.com/hackebrot/pytest-md

## Summary

65 tests ran in 403.69 seconds

- 4 failed
- 59 passed
- 2 skipped

## 4 failed

### test_hauteur_tour_montparnasse.py

`test_hauteur_tour_montparnasse` 1.95s

```
test_hauteur_tour_montparnasse.py:36: in test_hauteur_tour_montparnasse
    assert tool_name in tool_names_called, f"{tool_name} tool was not called"
E   AssertionError: gpf_search_types tool was not called
E   assert 'gpf_search_types' in {'altitude'}
```

### test_map_commune_saint_mande.py

`test_map_commune_saint_mande` 13.10s

```
test_map_commune_saint_mande.py:31: in test_map_commune_saint_mande
    assert tool_name in tool_names_called, f"{tool_name} tool was not called"
E   AssertionError: adminexpress tool was not called
E   assert 'adminexpress' in {'geocode', 'gpf_describe_type', 'gpf_get_features_layer', 'gpf_search_types', 'show_map'}
```

### test_map_lycees_2km_chateau_vincennes.py

`test_map_lycees_2km_chateau_vincennes` 32.12s

```
test_map_lycees_2km_chateau_vincennes.py:49: in test_map_lycees_2km_chateau_vincennes
    assert len(feature_collection["features"]) == EXPECTED_FEATURE_COUNT, \
E   AssertionError: Expected 17 high schools in the displayed layer, got 15
E   assert 15 == 17
E    +  where 15 = len([{'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.469561', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...]]]]}, 'geometry_name': 'geometrie', ...}, {'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.519992', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...]]]]}, 'geometry_name': 'geometrie', ...}, {'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.368154', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...]]]]}, 'geometry_name': 'geometrie', ...}, {'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.368155', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...]]]]}, 'geometry_name': 'geometrie', ...}, {'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.537768', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...]]]]}, 'geometry_name': 'geometrie', ...}, {'type': 'Feature', 'id': 'zone_d_activite_ou_d_interet.537804', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[...], [...], [...], [...], [...], [...], ...]]]}, 'geometry_name': 'geometrie', ...}, ...])
```

### test_nearest_lycee_chateau_vincennes.py

`test_nearest_lycee_chateau_vincennes` 104.07s

```
test_nearest_lycee_chateau_vincennes.py:40: in test_nearest_lycee_chateau_vincennes
    assert any(
E   AssertionError: Expected dwithin_point_filter from the château with spatial_extras containing distance_to_filter_center, got [{'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom', 'type_etablissement'], 'where': [{'property': 'type_etablissement', 'operator': 'eq', 'value': 'lycée'}], 'intersects_point_filter': {'lon': 2.439144, 'lat': 48.844676}, 'limit': 20, 'order_by': [{'property': 'distance_to_filter_center', 'direction': 'asc'}]}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom', 'nature_detaillee'], 'where': [{'property': 'nature_detaillee', 'operator': 'eq', 'value': 'Lycée'}], 'intersects_point_filter': {'lon': 2.439144, 'lat': 48.844676}, 'limit': 20, 'order_by': [{'property': 'distance_to_filter_center', 'direction': 'asc'}], 'spatial_extras': ['distance_to_filter_center']}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom', 'nature_detaillee'], 'where': [{'property': 'nature_detaillee', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.439144, 'lat': 48.844676, 'distance_m': 2000}, 'limit': 20, 'order_by': [{'property': 'distance_to_filter_center', 'direction': 'asc'}]}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom', 'nature'], 'where': [{'property': 'nature', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.439144, 'lat': 48.844676, 'distance_m': 2000}, 'limit': 20, 'order_by': [{'property': 'distance_to_filter_center', 'direction': 'asc'}]}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom', 'nature'], 'where': [{'property': 'nature', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.439144, 'lat': 48.844676, 'distance_m': 2000}, 'limit': 20, 'spatial_extras': ['distance_to_filter_center'], 'order_by': [{'property': 'distance_to_filter_center', 'direction': 'asc'}]}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['nom'], 'where': [{'property': 'nature', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.439144, 'lat': 48.844676, 'distance_m': 2000}, 'limit': 20, 'spatial_extras': ['distance_to_filter_center']}, {'typename': 'BDTOPO_V3:zone_d_activite_ou_d_interet', 'select': ['toponyme'], 'where': [{'property': 'nature', 'operator': 'eq', 'value': 'Lycée'}], 'dwithin_point_filter': {'lon': 2.439144, 'lat': 48.844676, 'distance_m': 2000}, 'limit': 20, 'spatial_extras': ['distance_to_filter_center']}]
E   assert False
E    +  where False = any(<generator object test_nearest_lycee_chateau_vincennes.<locals>.<genexpr> at 0x75613dff6c50>)
```

## 59 passed

### test_adminexpress.py

`test_adminexpress` 2.74s

### test_altitude.py

`test_altitude` 3.00s

### test_area_lac_daumesnil.py

`test_area_lac_daumesnil` 13.25s

### test_assiette_sup.py

`test_assiette_sup` 26.00s

### test_cadastre.py

`test_cadastre` 7.85s

### test_chaining_cadastre_urbanisme.py

`test_chaining_geocode_cadastre_urbanisme` 16.12s

### test_chaining_discovery.py

`test_chaining_discovery` 18.33s

### test_chaining_geocode_adminexpress.py

`test_chaining_geocode_adminexpress` 4.14s

### test_chaining_geocode_altitude.py

`test_chaining_geocode_altitude` 12.67s

### test_chaining_geocode_assiette_sup.py

`test_chaining_geocode_assiette_sup` 12.13s

### test_chaining_geocode_distance.py

`test_chaining_geocode_distance` 9.47s

### test_count_batiment_30m_angouleme.py

`test_count_batiment_30m_angouleme` 7.44s

### test_count_batiment_bbox_chateau_vincennes.py

`test_count_batiment_bbox_chateau_vincennes` 3.89s

### test_count_batiment_saint_mande.py

`test_count_batiment_saint_mande` 5.84s

### test_count_lycees_15min_mairie_saint_mande.py

`test_count_lycees_15min_mairie_saint_mande` 15.42s

### test_count_lycees_2km_chateau_vincennes.py

`test_count_lycees_2km_chateau_vincennes` 13.55s

### test_describe_type.py

`test_describe_type` 17.27s

### test_france_capital.py

`test_agent_creation_call_and_paris_in_response` 0.79s

### test_geocode.py

`test_geocode` 2.01s

### test_geocode_address_not_found.py

`test_geocode_address_not_found` 1.44s

### test_get_feature_by_id.py

`test_get_feature_by_id` 4.45s

### test_get_features.py

`test_get_features` 7.50s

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

### test_highest_batiment_bbox_chateau_vincennes.py

`test_highest_batiment_bbox_chateau_vincennes` 19.33s

### test_search_batiment.py

`test_search_batiment` 4.48s

### test_search_ecoles.py

`test_search_ecoles` 7.36s

### test_tools_discovery.py

`test_all_tools_exposed` 0.00s

### test_urbanisme.py

`test_urbanisme` 15.09s

## 2 skipped

### test_count_batiment_vendee.py

`test_count_batiment_vendee` 0.00s

### test_mcp_concurrency.py

`test_concurrent_tool_calls_are_not_crossed` 0.00s
