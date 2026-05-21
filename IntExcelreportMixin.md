{
  "Version": "8.3.2.4199",
  "UId": "b2b83a7f-a10e-4f08-849e-7bab9f493244",
  "ManagerName": "ClientUnitSchemaManager",
  "Name": "IntExcelreportMixin",
  "Caption": "IntExcelreportMixin",
  "ExtendParent": false,
  "DenyExtending": false,
  "Description": "",
  "Less": ".report-mini-page-container {
\n\twidth: 400px;
\n
\n\t.report-checkbox-control {
\n\t\tdisplay: flex!important;
\n\t\tmargin-top: 10px;
\n\t}
\n\t.report-checkbox-control .label-wrap {
\n\t\torder: 2;
\n\t}
\n\t.report-checkbox-control .control-wrap {
\n\t\tflex-basis: 30px;
\n\t}
\n}
\n
\n#IntModalBoxRelatedSchemasContainer {
\n\tmin-width: initial;
\n\t
\n\t.tip-label-wrap {
\n\t\ttext-align: left!important;
\n\t}
\n}
\n
\n#IntReportFiltersDetailContainer {
\n\t.filteredit-group {
\n\t\twidth: auto!important;
\n\t}
\n}
\n.hide-columns #IntReportColumnsDetailDetailControlGroup {
\n\tpadding-bottom: 0;
\n\t
\n\t#IntReportColumnsDetailColumnsContainer {
\n\t\tdisplay: none;
\n\t}
\n}",
  "Js": "define(\"IntExcelreportMixin\", [\"IntExcelreportMixinResources\", \"ServiceHelper\", \"IntReportProfileHelper\", \"MaskHelper\",\r
\n\t\"IntReportConstants\", \"GridUtilitiesV2\"],\r
\n\tfunction(resources, ServiceHelper, IntReportProfileHelper, MaskHelper, constants) {\r
\n\r
\n\tExt.define(\"Terrasoft.configuration.mixins.IntExcelreportMixin\", {\r
\n\t\talternateClassName: \"Terrasoft.IntExcelreportMixin\",\r
\n\r
\n\t\tmixins: {\r
\n\t\t\tGridUtilities: \"Terrasoft.GridUtilities\"\r
\n\t\t},\r
\n\r
\n\t\tinitIntExcelReportsMenuItems: function(folderName, entity) {\r
\n\r
\n          var pageCollection = this.get(\"IntExcelReportPageList\") || Ext.create(\"Terrasoft.BaseViewModelCollection\");\r
\n          var sectionCollection = this.get(\"IntExcelReportSectionList\") || Ext.create(\"Terrasoft.BaseViewModelCollection\");\r
\n\r
\n         \r
\n          \r
\n          pageCollection.clear();\r
\n          sectionCollection.clear();\r
\n          \r
\n          console.log(folderName, entity);\r
\n          if (!entity || entity==null) {\r
\n\r
\n                 var noneMenuItem = this.getButtonMenuItem({\r
\n                  Id: \"None\",\r
\n                  Tag: \"None\",\r
\n                  Caption: \"No reports found\",\r
\n                  Click: { \"bindTo\": \"None\" } \r
\n              });\r
\n      \r
\n             \r
\n              pageCollection.add(\"None\", noneMenuItem);\r
\n              sectionCollection.add(\"None\", noneMenuItem);\r
\n              \r
\n              console.log(\"Menu item 'None' added successfully.\");\r
\n              return; \r
\n          }\r
\n\r
\n          var id = entity.get(\"Id\");\r
\n          console.log(id);\r
\n\r
\n          \r
\n          \r
\n           var menuItemCaption = entity.get(\"IntName\");\r
\n\r
\n        \r
\n          if (folderName) {\r
\n              menuItemCaption =  folderName;\r
\n          }\r
\n      \r
\n        \r
\n          var menuItem = this.getButtonMenuItem({\r
\n              Id: id,\r
\n              Tag: id,\r
\n              Caption: menuItemCaption,\r
\n              Click: { \"bindTo\": \"createIntExcelReport\" }\r
\n          });\r
\n      \r
\n         \r
\n      \r
\n          // Check the type of the report and add it to the appropriate collection\r
\n         if (entity.get(\"IntExcelReportType\").value === constants.ReportType.EditPageReport) {\r
\n                    pageCollection.add(id, menuItem);\r
\n                    console.log(\"Menu item added to pageCollection:\", menuItem);\r
\n                } else {\r
\n                    sectionCollection.add(id, menuItem);\r
\n                    console.log(\"Menu item added to sectionCollection:\", menuItem);\r
\n                }\r
\n\r
\n                console.log(\"Page Collection after adding item:\", pageCollection);\r
\n                console.log(\"Section Collection after adding item:\", sectionCollection);\r
\n          \r
\n          \r
\n\t\t},\r
\n\t\tgetIntExcelReportSectionButtonVisible: function() {\r
\n\t\t\tvar sectionCollection = this.get(\"IntExcelReportSectionList\");\r
\n\t\t\treturn !this.isAddOrCopyMode() && sectionCollection.getCount() > 0;\r
\n\t\t},\r
\n\t\tgetIntExcelReportPageButtonVisible: function() {\r
\n\t\t\tvar pageCollection = this.get(\"IntExcelReportPageList\");\r
\n\t\t\treturn !this.isAddOrCopyMode() && pageCollection.getCount() > 0;\r
\n\t\t},\r
\n\t\tisAddOrCopyMode: function() {\r
\n\t\t\treturn this.isAddMode && this.isAddMode() || this.isCopyMode && this.isCopyMode();\r
\n\t\t},\r
\n\t\tcreateIntExcelReport: function(reportId) {\r
\n\t\t\tthis.getIntExcelReportWithFilters(reportId, this.getExcelReportFilters());\r
\n\t\t},\r
\n\t\tgetExcelReportFilters: function() {\r
\n\t\t\tif (this.get(\"IsCardVisible\") || this.get(\"IsCardOpened\")) {\r
\n\t\t\t\treturn this.Terrasoft.createColumnFilterWithParameter(Terrasoft.ComparisonType.EQUAL,\r
\n\t\t\t\t\tthis.primaryColumnName, this.getCurrentRecordId());\r
\n\t\t\t} else {\r
\n\t\t\t\treturn this.getFilters();\r
\n\t\t\t}\r
\n\t\t},\r
\n\t\tgetHiddenSchemasFilter: function() {\r
\n\t\t\tvar filters = this.Terrasoft.createFilterGroup();\r
\n\t\t\tfilters.name = \"schemaFilters\";\r
\n\t\t\tfilters.addItem(this.Terrasoft.createColumnFilterWithParameter(Terrasoft.ComparisonType.EQUAL,\r
\n\t\t\t\t\"ExtendParent\", false));\r
\n\t\t\tfilters.addItem(this.Terrasoft.createColumnFilterWithParameter(Terrasoft.ComparisonType.NOT_START_WITH,\r
\n\t\t\t\t\"Name\", \"VwSys\"));\r
\n\t\t\tfilters.addItem(this.Terrasoft.createColumnFilterWithParameter(this.Terrasoft.ComparisonType.NOT_START_WITH,\r
\n\t\t\t\t\"Name\", \"Sys\"));\r
\n\t\t\tfilters.addItem(this.Terrasoft.createColumnFilterWithParameter(this.Terrasoft.ComparisonType.EQUAL,\r
\n\t\t\t\t\"ManagerName\", \"EntitySchemaManager\"\r
\n\t\t\t));\r
\n\t\t\tfilters.addItem(this.Terrasoft.createColumnIsNotNullFilter(\"Caption\"));\r
\n\t\t\treturn filters;\r
\n\t\t},\r
\n\t\tgetCurrentRecordId: function() {\r
\n\t\t\treturn this.get(\"Id\");\r
\n\t\t},\r
\n\t\tgetFileName: function(reportId) {\r
\n\t\t\tvar reportCollection = this.Ext.create(\"Terrasoft.BaseViewModelCollection\");\r
\n\t\t\tif (this.get(\"IsCardVisible\") || this.get(\"IsCardOpened\")) {\r
\n\t\t\t\treportCollection = this.get(\"IntExcelReportPageList\");\r
\n\t\t\t} else {\r
\n\t\t\t\treportCollection = this.get(\"IntExcelReportSectionList\");\r
\n\t\t\t}\r
\n\t\t\tvar report = reportCollection.collection.getByKey(reportId);\r
\n\t\t\treturn report ? report.get(\"Caption\") : null;\r
\n\t\t},\r
\n\t\tgetIntExcelReport: function(esq, reportId) {\r
\n\t\t\tvar fileName = this.getFileName(reportId) || esq.rootSchema.name;\r
\n\t\t\tvar recordCollection = [];\r
\n\t\t\tvar masterRecordId = this.getCurrentRecordId();\r
\n\t\t\tif (masterRecordId) {\r
\n\t\t\t\trecordCollection.push(masterRecordId);\r
\n\t\t\t}\r
\n\t\t\tvar requestData = {\r
\n\t\t\t\tEsqString: esq.serialize(),\r
\n\t\t\t\tReportId: reportId,\r
\n\t\t\t\tRecordCollection: recordCollection\r
\n\t\t\t};\r
\n\t\t\tthis.callIntExcelReportService(requestData, fileName);\r
\n\t\t},\r
\n\t\tcallIntExcelReportService: function(requestData, fileName) {\r
\n\t\t\tvar maskCaption = resources.localizableStrings.MaskCaption;\r
\n\t\t\tMaskHelper.ShowBodyMask({\r
\n\t\t\t\tcaption: maskCaption,\r
\n\t\t\t\ttimeout: 0.0001\r
\n\t\t\t});\r
\n\t\t\tvar config = {\r
\n\t\t\t\tserviceName: \"IntExcelReportService\",\r
\n\t\t\t\tmethodName: \"GetExportFiltersKey\",\r
\n\t\t\t\tcallback: function(response) {\r
\n\t\t\t\t\tif (response && response.success && response.key) {\r
\n\t\t\t\t\t\tthis.downloadIntExcelReport(fileName, response.key);\r
\n\t\t\t\t\t} else {\r
\n\t\t\t\t\t\tvar errorMessage = Ext.isEmpty(response.errorInfo) ? response.message : response.errorInfo.message;\r
\n\t\t\t\t\t\tvar errorCode = (Ext.isEmpty(response.errorInfo)) ? null : response.errorInfo.errorCode;\r
\n\t\t\t\t\t\tif (errorMessage) {\r
\n\t\t\t\t\t\t\tif (errorCode === \"SqlException\") {\r
\n\t\t\t\t\t\t\t\terrorMessage += \"\\r\
\n\\r\
\n\" + resources.localizableStrings.SqlExceptionHint;\r
\n\t\t\t\t\t\t\t}\r
\n\t\t\t\t\t\t\tthis.showInformationDialog(errorMessage);\r
\n\t\t\t\t\t\t}\r
\n\t\t\t\t\t}\r
\n\t\t\t\t\tMaskHelper.HideBodyMask();\r
\n\t\t\t\t},\r
\n\t\t\t\tdata: requestData,\r
\n\t\t\t\tscope: this,\r
\n\t\t\t\ttimeout: 5 * 60 * 1000\r
\n\t\t\t};\r
\n\r
\n\t\t\tServiceHelper.callService(config);\r
\n\t\t},\r
\n\t\tdownloadIntExcelReport: function(fileName, key) {\r
\n\t\t\tvar csvFile = document.createElement(\"a\");\r
\n\t\t\tcsvFile.href = this.getDownloadLink(fileName, key);\r
\n\t\t\tcsvFile.download = fileName + \".xlsx\";\r
\n\t\t\tdocument.body.appendChild(csvFile);\r
\n\t\t\tcsvFile.click();\r
\n\t\t\tdocument.body.removeChild(csvFile);\r
\n\t\t},\r
\n\t\tgetDownloadLink: function(fileName, key) {\r
\n\t\t\treturn Ext.String.format(\"../rest/{0}/{1}/{2}/{3}\", \"IntExcelReportService\",\r
\n\t\t\t\t\"GetExportFilteredData\", fileName, key);\r
\n\t\t},\r
\n\t\tgetIntExcelReportWithFilters: function(reportId, filters) {\r
\n\t\t\tvar profileKey = Ext.String.format(\"IntExcelReportFilterDetail_{0}\", reportId);\r
\n\t\t\tthis.Terrasoft.require([\"profile!\" + profileKey], function(profile) {\r
\n\t\t\t\tvar gridESQ = this.mixins.GridUtilities.getGridDataESQ.call(this);\r
\n\t\t\t\tthis.addCustomProfileColumns(gridESQ, profile);\r
\n\t\t\t\tif (filters) {\r
\n\t\t\t\t\tgridESQ.filters.addItem(filters);\r
\n\t\t\t\t}\r
\n\t\t\t\tthis.getIntExcelReport(gridESQ, reportId);\r
\n\t\t\t}, this);\r
\n\t\t},\r
\n\t\tprepareProfileColumns: function(profileSettings) {\r
\n\t\t\tvar profileColumns = [];\r
\n\t\t\tvar profile = profileSettings && profileSettings.DataGrid;\r
\n\t\t\tif (!profile) {\r
\n\t\t\t\treturn profileColumns;\r
\n\t\t\t}\r
\n\t\t\tvar gridsColumnsConfig = profile.isTiled ? profile.tiledConfig : profile.listedConfig;\r
\n\t\t\tif (gridsColumnsConfig) {\r
\n\t\t\t\tvar columnsConfig = this.Ext.decode(gridsColumnsConfig);\r
\n\t\t\t\tthis.Terrasoft.each(columnsConfig.items, function(item) {\r
\n\t\t\t\t\tprofileColumns.push({\r
\n\t\t\t\t\t\taggregationType: item.aggregationType,\r
\n\t\t\t\t\t\tcaption: item.caption,\r
\n\t\t\t\t\t\tdataValueType: item.dataValueType,\r
\n\t\t\t\t\t\tpath: item.path || item.bindTo,\r
\n\t\t\t\t\t\tsubFilters: this.Terrasoft.deserialize(item.serializedFilter),\r
\n\t\t\t\t\t\ttype: item.type || this.Terrasoft.GridCellType.TEXT\r
\n\t\t\t\t\t});\r
\n\t\t\t\t}, this);\r
\n\t\t\t}\r
\n\t\t\treturn profileColumns;\r
\n\t\t},\r
\n\t\taddCustomProfileColumns: function(esq, profile) {\r
\n\t\t\tvar allColumns = Boolean(profile && profile.DataGrid && profile.DataGrid.allColumns);\r
\n\t\t\tesq.allColumns = allColumns;\r
\n\t\t\tif (allColumns) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tvar profileColumns = this.prepareProfileColumns(profile);\r
\n\t\t\tthis.Terrasoft.each(profileColumns, function(column) {\r
\n\t\t\t\tvar columnName = column.caption;\r
\n\t\t\t\tif (!esq.columns.contains(columnName)) {\r
\n\t\t\t\t\tif (column.aggregationType) {\r
\n\t\t\t\t\t\tthis.addProfileAggregationColumn(esq, column, columnName);\r
\n\t\t\t\t\t} else {\r
\n\t\t\t\t\t\tesq.addColumn(column.path, columnName);\r
\n\t\t\t\t\t}\r
\n\t\t\t\t\tvar newColumn = esq.columns.get(columnName);\r
\n\t\t\t\t\tnewColumn.caption = column.caption;\r
\n\t\t\t\t}\r
\n\t\t\t}, this);\r
\n\t\t},\r
\n\t\tsaveDefaultGridColumns: function(profileKey, entitySchemaName) {\r
\n\t\t\tthis.getDefaultGridColumns(profileKey, entitySchemaName, function(profile) {\r
\n\t\t\t\tthis.Terrasoft.utils.saveUserProfile(profileKey, profile, true);\r
\n\t\t\t}, this);\r
\n\t\t},\r
\n\t\tgetDefaultGridColumns: function(profileKey, entitySchemaName, callback, scope) {\r
\n\t\t\tthis.loadEntitySchema(entitySchemaName, function() {\r
\n\t\t\t\tvar profile = IntReportProfileHelper.getEntityProfile(profileKey, entitySchemaName,\r
\n\t\t\t\t\tthis.Terrasoft.GridType.TILED);\r
\n\t\t\t\tprofile.DataGrid.isTiled = true;\r
\n\t\t\t\tif (callback) {\r
\n\t\t\t\t\tcallback.call(scope || this, profile);\r
\n\t\t\t\t}\r
\n\t\t\t}, this);\r
\n\t\t},\r
\n\t\tlookupSortFn: function(item1, item2) {\r
\n\t\t\treturn item1.displayValue.localeCompare(item2.displayValue);\r
\n\t\t},\r
\n\t\tloadEntitySchema: function(schema, callback, scope) {\r
\n\t\t\tif (!schema) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tvar entitySchema = this.getEntitySchema(schema);\r
\n\t\t\tif (entitySchema) {\r
\n\t\t\t\tif (callback) {\r
\n\t\t\t\t\tcallback.call(scope || this, entitySchema);\r
\n\t\t\t\t}\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tthis.Terrasoft.require([schema], function(result) {\r
\n\t\t\t\tif (callback) {\r
\n\t\t\t\t\tcallback.call(scope || this, result);\r
\n\t\t\t\t}\r
\n\t\t\t}, this);\r
\n\t\t},\r
\n\t\tgetEntitySchema: function(entitySchemaName) {\r
\n\t\t\tif (!entitySchemaName) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\treturn Terrasoft[entitySchemaName];\r
\n\t\t},\r
\n\t\tprepareRelatedEntitySchemaColumnList: function(filter, list) {\r
\n\t\t\tif (Ext.isEmpty(list)) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tlist.clear();\r
\n\t\t\tvar columns = this.Ext.create(\"Terrasoft.Collection\");\r
\n\t\t\tvar relatedEntitySchema = this.get(\"RelatedEntitySchema\");\r
\n\t\t\tvar relatedEntity = relatedEntitySchema && this.getEntitySchema(relatedEntitySchema.Name);\r
\n\t\t\tif (!relatedEntity) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tthis.Terrasoft.each(relatedEntity.columns, function(column) {\r
\n\t\t\t\tvar item = {\r
\n\t\t\t\t\tdisplayValue: column.caption,\r
\n\t\t\t\t\tvalue: column.uId\r
\n\t\t\t\t};\r
\n\t\t\t\tcolumns.add(item);\r
\n\t\t\t}, this);\r
\n\t\t\tcolumns.sortByFn(this.lookupSortFn);\r
\n\t\t\tlist.loadAll(columns);\r
\n\t\t},\r
\n\t\tprepareMasterEntitySchemaColumnList: function(filter, list) {\r
\n\t\t\tif (Ext.isEmpty(list)) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tlist.clear();\r
\n\t\t\tvar columns = this.Ext.create(\"Terrasoft.Collection\");\r
\n\t\t\tvar masterEntitySchema = this.get(\"MasterEntitySchema\");\r
\n\t\t\tvar masterEntity = masterEntitySchema && this.getEntitySchema(masterEntitySchema.Name);\r
\n\t\t\tif (!masterEntity) {\r
\n\t\t\t\treturn;\r
\n\t\t\t}\r
\n\t\t\tthis.Terrasoft.each(masterEntity.columns, function(column) {\r
\n\t\t\t\tvar item = {\r
\n\t\t\t\t\tdisplayValue: column.caption,\r
\n\t\t\t\t\tvalue: column.uId\r
\n\t\t\t\t};\r
\n\t\t\t\tcolumns.add(item);\r
\n\t\t\t}, this);\r
\n\t\t\tcolumns.sortByFn(this.lookupSortFn);\r
\n\t\t\tlist.loadAll(columns);\r
\n\t\t},\r
\n\t\tvalidateRelatedSchemasResponse: function(response) {\r
\n\t\t\tvar isSuccess = response && response.success;\r
\n\t\t\tif (!isSuccess) {\r
\n\t\t\t\tMaskHelper.HideBodyMask();\r
\n\t\t\t\tvar errorMessage = (Ext.isEmpty(response.errorInfo)) ? response.message : response.errorInfo.message;\r
\n\t\t\t\tvar errorCode = (Ext.isEmpty(response.errorInfo)) ? null : response.errorInfo.errorCode;\r
\n\t\t\t\tif (errorCode === \"SqlException\" &&\r
\n\t\t\t\t\terrorMessage.indexOf(\"UK_IntRelatedSchemas_IntExcelReportId_IntSheetName\") !== -1) {\r
\n\t\t\t\t\terrorMessage = resources.localizableStrings.SheetNameErrorMessage;\r
\n\t\t\t\t}\r
\n\t\t\t\tif (errorMessage) {\r
\n\t\t\t\t\tthis.showInformationDialog(errorMessage);\r
\n\t\t\t\t}\r
\n\t\t\t}\r
\n\t\t\treturn isSuccess;\r
\n\t\t},\r
\n\t\tsheetNameValidator: function(value) {\r
\n\t\t\tvar result = {\r
\n\t\t\t\tinvalidMessage: \"\"\r
\n\t\t\t};\r
\n\t\t\tif (Ext.isEmpty(value)) {\r
\n\t\t\t\treturn result;\r
\n\t\t\t}\r
\n\t\t\tvar valueSize = value.length;\r
\n\t\t\tvar reqExp = /^[^\\\\\\/\\[\\]*:?]*$/;\r
\n\t\t\tif (!reqExp.test(value)) {\r
\n\t\t\t\tresult.invalidMessage = resources.localizableStrings.SheetNameInvalidValueMessage;\r
\n\t\t\t} else if (valueSize > 31) {\r
\n\t\t\t\tvar message = Terrasoft.Resources.BaseViewModel.columnIncorrectTextRangeValidationMessage;\r
\n\t\t\t\tmessage += \" (\" + valueSize + \"/31)\";\r
\n\t\t\t\tresult.invalidMessage = message;\r
\n\t\t\t}\r
\n\t\t\treturn result;\r
\n\t\t},\r
\n\t\tfileNameValidator: function(value) {\r
\n\t\t\tvar result = {\r
\n\t\t\t\tinvalidMessage: \"\"\r
\n\t\t\t};\r
\n\t\t\tif (Ext.isEmpty(value)) {\r
\n\t\t\t\treturn result;\r
\n\t\t\t}\r
\n\t\t\tvar reqExp = /^[^\\\\\\/\\[\\]*:?$%&@£$€!½§~\\'«»<>~#\\-\\=\\+]*$/;\r
\n\t\t\tif (!reqExp.test(value)) {\r
\n\t\t\t\tresult.invalidMessage = resources.localizableStrings.FileNameErrorMessage;\r
\n\t\t\t}\r
\n\t\t\treturn result;\r
\n\t\t},\r
\n\t\tsheetNameAsyncValidate: function(callback, scope) {\r
\n\t\t\tvar result = {success: true};\r
\n\t\t\tif (this.changedValues && this.changedValues.IntSheetName) {\r
\n\t\t\t\tvar esq = Ext.create(\"Terrasoft.EntitySchemaQuery\", {\r
\n\t\t\t\t\trootSchemaName: \"IntRelatedSchemas\"\r
\n\t\t\t\t});\r
\n\t\t\t\tesq.addColumn(\"Id\");\r
\n\t\t\t\tesq.filters.addItem(esq.createColumnFilterWithParameter(this.Terrasoft.ComparisonType.EQUAL,\r
\n\t\t\t\t\t\"IntExcelReport\", this.get(\"Id\")));\r
\n\t\t\t\tesq.filters.addItem(esq.createColumnFilterWithParameter(this.Terrasoft.ComparisonType.EQUAL,\r
\n\t\t\t\t\t\"IntSheetName\", this.get(\"IntSheetName\")));\r
\n\t\t\t\tesq.getEntityCollection(function(response) {\r
\n\t\t\t\t\tif (this.validateResponse(response)) {\r
\n\t\t\t\t\t\tif (response.collection.getCount()) {\r
\n\t\t\t\t\t\t\tresult.message = resources.localizableStrings.SheetNameErrorMessage;\r
\n\t\t\t\t\t\t\tresult.success = false;\r
\n\t\t\t\t\t\t\tcallback.call(scope || this, result);\r
\n\t\t\t\t\t\t} else {\r
\n\t\t\t\t\t\t\tcallback.call(scope || this, result);\r
\n\t\t\t\t\t\t}\r
\n\t\t\t\t\t}\r
\n\t\t\t\t}, this);\r
\n\t\t\t} else {\r
\n\t\t\t\tcallback.call(scope || this, result);\r
\n\t\t\t}\r
\n\t\t},\r
\n\t\tsheetNameValidate: function() {\r
\n\t\t\tvar sheetName = this.get(\"MasterEntitySheetName\");\r
\n\t\t\tif (!this.Ext.isEmpty(sheetName) && sheetName === this.get(\"IntSheetName\")) {\r
\n\t\t\t\tthis.showInformationDialog(resources.localizableStrings.SheetNameErrorMessage);\r
\n\t\t\t\treturn false;\r
\n\t\t\t}\r
\n\t\t\treturn true;\r
\n\t\t}\r
\n\t});\r
\n\treturn Terrasoft.IntExcelreportMixin;\r
\n});\r
\n",
  "MetaData": "{\r
\n  \"MetaData\": {\r
\n    \"Schema\": {\r
\n      \"ManagerName\": \"ClientUnitSchemaManager\",\r
\n      \"UId\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n      \"A2\": \"IntExcelreportMixin\",\r
\n      \"A5\": \"f20dc070-07c3-4154-823d-76c27b2bdbe2\",\r
\n      \"B1\": [],\r
\n      \"B2\": [\r
\n        {\r
\n          \"UId\": \"40a12a35-7a4d-4673-9b54-bf09c99a5374\",\r
\n          \"A2\": \"SheetNameErrorMessage\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"d9670aee-5360-42bb-ac01-1fd85f22bc3f\"\r
\n        },\r
\n        {\r
\n          \"UId\": \"3f373ce5-2bf7-4efe-87a1-778235f8af0b\",\r
\n          \"A2\": \"SheetNameInvalidValueMessage\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"d9670aee-5360-42bb-ac01-1fd85f22bc3f\"\r
\n        },\r
\n        {\r
\n          \"UId\": \"e1f9f0b2-ca2f-482a-be56-47cfd8f0e6a3\",\r
\n          \"A2\": \"SqlExceptionHint\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"d9670aee-5360-42bb-ac01-1fd85f22bc3f\"\r
\n        },\r
\n        {\r
\n          \"UId\": \"210e2cf6-f297-4d41-922f-d2ced1afebb1\",\r
\n          \"A2\": \"IntExcelReportsButtonCaption\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"d9670aee-5360-42bb-ac01-1fd85f22bc3f\"\r
\n        },\r
\n        {\r
\n          \"UId\": \"d9cf8693-e3e9-4910-aeca-33d2b9dbcb3a\",\r
\n          \"A2\": \"MaskCaption\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"b8c854f6-eb63-43cb-9252-9b3a87d5f13e\"\r
\n        },\r
\n        {\r
\n          \"UId\": \"b7c6e646-3391-ad2a-9a6c-fa1ebb1642bc\",\r
\n          \"A2\": \"FileNameErrorMessage\",\r
\n          \"A3\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A4\": \"b2b83a7f-a10e-4f08-849e-7bab9f493244\",\r
\n          \"A5\": \"1856c85b-2ab2-4d85-816b-0bbb5f76436b\"\r
\n        }\r
\n      ],\r
\n      \"B3\": [],\r
\n      \"B6\": \"ddc6c3b7-c066-4772-b228-0bed216ae7a1\",\r
\n      \"B8\": \"7.9.1.3284\",\r
\n      \"HD1\": \"50e3acc0-26fc-4237-a095-849a1d534bd3\",\r
\n      \"HD4\": 1,\r
\n      \"HD6\": \"null\",\r
\n      \"HD5\": [],\r
\n      \"HD7\": [],\r
\n      \"HD8\": [],\r
\n      \"HD11\": []\r
\n    }\r
\n  }\r
\n}",
  "LocalizableValues": [
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "Caption",
      "Value": "IntExcelreportMixin",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.FileNameErrorMessage.Value",
      "Value": "Invalid name",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.IntExcelReportsButtonCaption.Value",
      "Value": "Excel reports",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.MaskCaption.Value",
      "Value": "Report generating...",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.SheetNameErrorMessage.Value",
      "Value": "Sheet name should be unique",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.SheetNameInvalidValueMessage.Value",
      "Value": "Invalid value",
      "ImageData": ""
    },
    {
      "Culture": "en-US",
      "ResourceType": "String",
      "Key": "LocalizableStrings.SqlExceptionHint.Value",
      "Value": "Please check filter settings",
      "ImageData": ""
    }
  ],
  "Properties": [
    {
      "Name": "CreatedInVersion",
      "Value": "7.9.1.3284"
    },
    {
      "Name": "Group",
      "Value": ""
    },
    {
      "Name": "SchemaType",
      "Value": "Module"
    }
  ]
}