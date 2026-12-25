# Configuration compatibility

New configurations use the English identifiers in `config/config.template.md`. User-facing values, languages, names and Notion property labels can be localized. Existing users need not rewrite their configuration.

Normalize the following legacy Portuguese identifiers in memory. Match by section/context, not global replacement; preserve underscores (including escaped Markdown underscores). Write confirmed changes using the original source identifiers. If canonical and alias keys both exist with different values, ask before using the conflicting field. For authorization and storage/account conflicts, stop before any affected operation.

| Context | Canonical | Legacy aliases |
|---|---|---|
| Section | profile | perfil |
| Section | style_rules | regras_de_estilo |
| Section | entities | entidades |
| Section | life_areas | areas_de_vida |
| Section | fixed_routines | rotinas_fixas |
| Section | schedule | horarios |
| Section | personality | personalidade |
| Section | commands | comandos |
| Section | capabilities | capacidades |
| Section | accounts | contas |
| Section | write_allowed | escrita_permitida |
| Section | read_only | somente_leitura |
| Section | do_not_touch | nao_tocar |
| Section | someday_maybe | algum_dia_talvez |
| Section | living_profile | perfil_vivo |
| profile | name, language, recording_language, timezone | nome, idioma, idioma_de_registro, fuso_horario (respectively) |
| profile | what_you_do, tone | o_que_faz, tratamento |
| fixed_routines | name, frequency, time, life_area, note, trigger | nome, frequencia, horario, area_de_vida, observacao, gatilho |
| schedule | daily_plan, debrief, weekly_review, time_tracking | plano_do_dia, debriefing, revisao_semanal, controle_de_horas |
| personality | catchphrases | bordoes |
| checkin / commands | daily_plan, debrief | plano_do_dia, debriefing |
| commands | capture, classify, weekly_review, section_name | captura, classificar, revisao_semanal, nome_da_secao |
| checkin | debrief_format, debrief_tone, where_to_save | formato_do_debriefing, tom_do_debriefing, onde_guardar |
| capabilities | tasks, projects, areas, resources, calendar, knowledge | tarefas, projetos, areas, recursos, agenda, conhecimento |
| capabilities | journal | diario |
| accounts | calendar | agenda |
| notion | tasks_data_source, projects_data_source, areas_data_source, resources_data_source, journal_data_source | tarefas_data_source, projetos_data_source, areas_data_source, recursos_data_source, diario_data_source |
| notion | home_page, start_here_page, today_page | pagina_para, pagina_inicio, pagina_hoje |
| someday_maybe | where | onde |

Map only when meanings are unambiguous. Confirm ambiguous page roles (especially home vs. Start here); never infer permissions from a title. Preserve unknown sections and fields, including user-specific classification notes.

If recording_language is missing, use language without requiring onboarding again. If journal capability is absent but a valid Notion journal data source is explicit, use the Notion journal adapter. If storage.adapter is absent and the existing config explicitly selects Notion or supplies Notion data source identifiers, continue with Notion. Otherwise ask. An explicit conflicting adapter selection requires clarification; Obsidian is not live.

Canonical keys are a compatibility convention, not a parser or authorization boundary. Actual access must be limited by the connected tools.
