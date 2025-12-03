ipf:
  admin:
    service: ${ADMIN_SERVICE:http://10.10.50.73}
    port: ${ADMIN_PORT:7001}
  designer:
    apf-scaling: ${APF_SCALING:0.08}
    apf-change-table-name-with-underline: ${TABLE_NAME_WITH_UNDERLINE:false}
    apf-change-source-attr-name-with-underline: ${SOURCE_ATTR_NAME_WITH_UNDERLINE:false}
    apf-change-output-attr-name-with-underline: ${OUTPUT_ATTR_NAME_WITH_UNDERLINE:false}
    apf-change-dsd-column-name-with-underline: ${DSD_COLUMN_NAME_WITH_UNDERLINE:false}



upperCase
withUnderline