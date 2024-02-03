# Список кейсов для тестирования

Case statuses:

- TODO
- On review
- Done

## XmlDocument

| Type        | Test type     | Test file                                            | Status    |
| ----------- | ------------- | ---------------------------------------------------- | --------- |
| XmlDocument | LastSavedData | [xmldocument.types.ts](./tests/xmldocument.types.ts) | On review |
| XmlDocument | TopElem       | [xmldocument.types.ts](./tests/xmldocument.types.ts) | On review |

## XmlElem

| Type    | Test type      | Test file                                    | Status    |
| ------- | -------------- | -------------------------------------------- | --------- |
| XmlElem | Doc            | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | Parent         | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | Value примитив | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | Value объект   | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | ForeignElem    | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | OptForeignElem | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | Child()        | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | OptChild()     | [xmlelem.types.ts](./tests/xmlelem.types.ts) | On review |
| XmlElem | NextSibling    | [xmlelem.types.ts](./tests/xmlelem.types.ts) | TODO      |

## XmlMultiElem

| Type         | Test type      | Test file                                              | Status    |
| ------------ | -------------- | ------------------------------------------------------ | --------- |
| XmlMultiElem | Doc            | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | On review |
| XmlMultiElem | Parent         | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | On review |
| XmlMultiElem | Value примитив | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | TODO      |
| XmlMultiElem | Value объект   | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | TODO      |
| XmlMultiElem | Child()        | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | TODO      |
| XmlMultiElem | OptChild()     | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | TODO      |
| XmlMultiElem | NextSibling    | [xmlmultielem.types.ts](./tests/xmlmultielem.types.ts) | TODO      |

## XmlMultiElemObject

| Type               | Test type      | Test file                                                          | Status    |
| ------------------ | -------------- | ------------------------------------------------------------------ | --------- |
| XmlMultiElemObject | Doc            | [xmlmultielemobject.types.ts](./tests/xmlmultielemobject.types.ts) | On review |
| XmlMultiElemObject | Parent         | [xmlmultielemobject.types.ts](./tests/xmlmultielemobject.types.ts) | On review |
| XmlMultiElemObject | Instances      | [xmlmultielemobject.types.ts](./tests/xmlmultielemobject.types.ts) | On review |
| XmlMultiElemObject | Value примитив | [xmlmultielemobject.types.ts](./tests/xmlmultielemobject.types.ts) | TODO      |
| XmlMultiElemObject | Value объект   | [xmlmultielemobject.types.ts](./tests/xmlmultielemobject.types.ts) | TODO      |

# Замеченные особености

- `XmlElem.Child()` и `XmlElem.OptChild()` - должен иметь доступ только к атрибутам не являющимися функциями.
