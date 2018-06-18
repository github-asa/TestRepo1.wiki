
-- SELECT Col1, Col12, Col3, COUNT(*) AS [RowCount]
-- FROM TableName
-- GROUP BY Col1, Col12, Col3,
-- HAVING COUNT(*) > 1

-- Get any duplicates from DataAssetFunction table
-- SELECT * FROM [dbo].[DataAssetFunction]

SELECT DataAssetId, SearchTypeId, [Function], MembershipSchemeRequired, COUNT(*) AS [RowCount]
FROM DataAssetFunction
GROUP BY DataAssetId, SearchTypeId, [Function], MembershipSchemeRequired
HAVING COUNT(*) > 1

-- Get any duplicates from DataAsset table
-- SELECT * FROM DataAsset

SELECT DataAssetId, [Name], [Type], CountryCode, COUNT(*) AS [RowCount]
FROM DataAsset
GROUP BY DataAssetId, [Name], [Type], CountryCode
HAVING COUNT(*) > 1

-- Get any duplicates from SearchType table
-- SELECT * FROM SearchType

SELECT [SearchTypeId], [Code], [Description], COUNT(*) AS [RowCount]
FROM SearchType
GROUP BY [SearchTypeId], [Code], [Description]
HAVING COUNT(*) > 1
