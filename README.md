const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

function traverseMatrix(mat) {
  let result = [];

  for (let i = 0; i < mat.length; i++) {
    for (let j = 0; j < mat[i].length; j++) {
      result.push(mat[i][j]);
    }
  }

  return result;
}

console.log(traverseMatrix(matrix)); 
