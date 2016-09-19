
-- Create a input table with the layout
IF OBJECT_ID('tempdb..#layout') IS NOT NULL
	DROP TABLE #layout
GO
CREATE TABLE #layout
	(
		[Key] CHAR(1),
		IsVowel INT,
		X INT,
		Y INT
	)

-- Add the given layout data
INSERT INTO #layout ([Key], IsVowel, X, Y)
VALUES
	('A', 1, 1, 1),
	('B', 0, 2, 1),
	('C', 0, 3, 1),
	('D', 0, 4, 1),
	('E', 1, 5, 1),
	('F', 0, 1, 2),
	('G', 0, 2, 2),
	('H', 0, 3, 2),
	('I', 1, 4, 2),
	('J', 0, 5, 2),
	('K', 0, 1, 3),
	('L', 0, 2, 3),
	('M', 0, 3, 3),
	('N', 0, 4, 3),
	('O', 1, 5, 3),
	('1', 0, 2, 4),
	('2', 0, 3, 4),
	('3', 0, 4, 4)


-- Get all the valid moves
IF OBJECT_ID('tempdb..#moveoffsets') IS NOT NULL
	DROP TABLE #moveoffsets
GO

CREATE TABLE #moveoffsets
	(
	OffsetId INT,
	XOffset INT,
	YOffset INT
	)

INSERT INTO #moveoffsets (OffsetId, XOffset, YOffset)
VALUES
	(1, +2, +1), -- 1a
	(2, -2, +1), -- 1b
	(3, +2, -1), -- 1c
	(4, -2, -1), -- 1d
	(5, +1, +2), -- 2a
	(6, -1, +2), -- 2b
	(7, +1, -2), -- 2c
	(8, -1, -2)  -- 2d

-- Get all the valid moves
IF OBJECT_ID('tempdb..#moves') IS NOT NULL
	DROP TABLE #moves
GO

CREATE TABLE #moves
	(
	[Start] CHAR(1),
	[END] CHAR(1),
	IsVowelMove INT
	)

DECLARE @iter INT
DECLARE @XOffset INT
DECLARE @YOffset INT

SELECT @iter = min(OffsetId) FROM #moveoffsets


WHILE @iter IS NOT NULL
BEGIN 

	SELECT
		@XOffset = XOffset, @YOffset = YOffset
	FROM
		#moveoffsets
	WHERE
		OffsetId = @iter

	INSERT INTO #moves ([Start], [END], IsVowelMove)
		SELECT [before].[Key], [after].[key], [after].IsVowel
		FROM 
			#layout [before]
		INNER JOIN
				#layout [after]
			ON
					[after].Y = [before].Y + @YOffset
				AND [after].X = [before].X + @XOffset
		

	SELECT @iter = min(OffsetId) FROM #moveoffsets
		WHERE OffsetId > @iter

END

-- all possible moves
-- SELECT * FROM #moves

-- generate sequence of 10 
IF OBJECT_ID('tempdb..#Results') IS NOT NULL
	DROP TABLE #Results
GO

-- Start with a key and then use a move to get the next key, create a chain to get a sequence of 10

SELECT
	seq1.[Key] as pos1, seq2.[END] as pos2, seq3.[END] as pos3, seq4.[END] as pos4, seq5.[END] as pos5, 
	seq6.[END] as pos6, seq7.[END] as pos7, seq8.[END] as pos8, seq9.[END] as pos9, seq10.[END] as pos10
INTO
	#Results
FROM
	#layout seq1
	INNER JOIN
		#moves seq2
		ON seq1.[Key] = seq2.[Start]
	INNER JOIN
		#moves seq3
		ON seq2.[END] = seq3.[Start]
	INNER JOIN
		#moves seq4
		ON seq3.[END] = seq4.[Start]
	INNER JOIN
		#moves seq5
		ON seq4.[END] = seq5.[Start]
	INNER JOIN
		#moves seq6
		ON seq5.[END] = seq6.[Start]
	INNER JOIN
		#moves seq7
		ON seq6.[END] = seq7.[Start]
	INNER JOIN
		#moves seq8
		ON seq7.[END] = seq8.[Start]
	INNER JOIN
		#moves seq9
		ON seq8.[END] = seq9.[Start]
	INNER JOIN
		#moves seq10
		ON seq9.[END] = seq10.[Start]
	WHERE
		(seq1.IsVowel + seq2.IsVowelMove + seq3.IsVowelMove + seq4.IsVowelMove + seq5.IsVowelMove + seq6.IsVowelMove
		+ seq7.IsVowelMove + seq8.IsVowelMove + seq9.IsVowelMove + seq10.IsVowelMove) <= 2

-- Display number of sequences
SELECT COUNT(*) as [Number of Sequences]
FROM #Results