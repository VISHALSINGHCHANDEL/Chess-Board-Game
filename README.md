# Chess-Board-Game
import React, { useState } from 'react';

const ChessGame = () => {
  const initBoard = () => {
    const board = Array(8).fill(null).map(() => Array(8).fill(null));
    
    // Black pieces
    board[0] = ['♜', '♞', '♝', '♛', '♚', '♝', '♞', '♜'];
    board[1] = Array(8).fill('♟');
    
    // White pieces
    board[6] = Array(8).fill('♙');
    board[7] = ['♖', '♘', '♗', '♕', '♔', '♗', '♘', '♖'];
    
    return board;
  };

  const [board, setBoard] = useState(initBoard());
  const [selected, setSelected] = useState(null);
  const [turn, setTurn] = useState('white');
  const [validMoves, setValidMoves] = useState([]);

  const isWhite = (piece) => piece && '♔♕♖♗♘♙'.includes(piece);
  const isBlack = (piece) => piece && '♚♛♜♝♞♟'.includes(piece);

  const getPieceType = (piece) => {
    const types = {
      '♔': 'king', '♚': 'king',
      '♕': 'queen', '♛': 'queen',
      '♖': 'rook', '♜': 'rook',
      '♗': 'bishop', '♝': 'bishop',
      '♘': 'knight', '♞': 'knight',
      '♙': 'pawn', '♟': 'pawn'
    };
    return types[piece];
  };

  const getValidMoves = (row, col, piece) => {
    const moves = [];
    const type = getPieceType(piece);
    const isWhitePiece = isWhite(piece);

    const addMove = (r, c) => {
      if (r >= 0 && r < 8 && c >= 0 && c < 8) {
        const target = board[r][c];
        if (!target || (isWhitePiece ? isBlack(target) : isWhite(target))) {
          moves.push([r, c]);
          return !target;
        }
      }
      return false;
    };

    if (type === 'pawn') {
      const dir = isWhitePiece ? -1 : 1;
      const startRow = isWhitePiece ? 6 : 1;
      
      if (!board[row + dir]?.[col]) {
        moves.push([row + dir, col]);
        if (row === startRow && !board[row + 2 * dir]?.[col]) {
          moves.push([row + 2 * dir, col]);
        }
      }
      
      [[row + dir, col - 1], [row + dir, col + 1]].forEach(([r, c]) => {
        if (board[r]?.[c] && (isWhitePiece ? isBlack(board[r][c]) : isWhite(board[r][c]))) {
          moves.push([r, c]);
        }
      });
    }

    if (type === 'knight') {
      [[2,1],[2,-1],[-2,1],[-2,-1],[1,2],[1,-2],[-1,2],[-1,-2]].forEach(([dr, dc]) => {
        addMove(row + dr, col + dc);
      });
    }

    if (type === 'rook' || type === 'queen') {
      [[1,0],[-1,0],[0,1],[0,-1]].forEach(([dr, dc]) => {
        for (let i = 1; i < 8; i++) {
          if (!addMove(row + dr * i, col + dc * i)) break;
        }
      });
    }

    if (type === 'bishop' || type === 'queen') {
      [[1,1],[1,-1],[-1,1],[-1,-1]].forEach(([dr, dc]) => {
        for (let i = 1; i < 8; i++) {
          if (!addMove(row + dr * i, col + dc * i)) break;
        }
      });
    }

    if (type === 'king') {
      [[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]].forEach(([dr, dc]) => {
        addMove(row + dr, col + dc);
      });
    }

    return moves;
  };

  const handleClick = (row, col) => {
    const piece = board[row][col];

    if (selected) {
      const isValid = validMoves.some(([r, c]) => r === row && c === col);
      
      if (isValid) {
        const newBoard = board.map(r => [...r]);
        newBoard[row][col] = board[selected[0]][selected[1]];
        newBoard[selected[0]][selected[1]] = null;
        setBoard(newBoard);
        setTurn(turn === 'white' ? 'black' : 'white');
        setSelected(null);
        setValidMoves([]);
      } else if (piece && ((turn === 'white' && isWhite(piece)) || (turn === 'black' && isBlack(piece)))) {
        setSelected([row, col]);
        setValidMoves(getValidMoves(row, col, piece));
      } else {
        setSelected(null);
        setValidMoves([]);
      }
    } else if (piece && ((turn === 'white' && isWhite(piece)) || (turn === 'black' && isBlack(piece)))) {
      setSelected([row, col]);
      setValidMoves(getValidMoves(row, col, piece));
    }
  };

  const isValidMove = (row, col) => validMoves.some(([r, c]) => r === row && c === col);

  return (
    <div className="flex flex-col items-center justify-center min-h-screen bg-gradient-to-br from-slate-800 to-slate-900 p-8">
      <div className="mb-6 text-center">
        <h1 className="text-4xl font-bold text-white mb-2">Chess</h1>
        <p className="text-xl text-slate-300">
          Turn: <span className="font-semibold capitalize">{turn}</span>
        </p>
      </div>
      
      <div className="inline-block shadow-2xl rounded-lg overflow-hidden border-4 border-slate-700">
        {board.map((row, rowIdx) => (
          <div key={rowIdx} className="flex">
            {row.map((piece, colIdx) => {
              const isLight = (rowIdx + colIdx) % 2 === 0;
              const isSelected = selected && selected[0] === rowIdx && selected[1] === colIdx;
              const isValid = isValidMove(rowIdx, colIdx);
              
              return (
                <div
                  key={colIdx}
                  onClick={() => handleClick(rowIdx, colIdx)}
                  className={`w-16 h-16 flex items-center justify-center text-5xl cursor-pointer relative transition-all
                    ${isLight ? 'bg-amber-100' : 'bg-amber-700'}
                    ${isSelected ? 'ring-4 ring-blue-400 ring-inset' : ''}
                    ${isValid ? 'ring-4 ring-green-400 ring-inset' : ''}
                    hover:brightness-110`}
                >
                  {piece}
                  {isValid && !piece && (
                    <div className="absolute w-4 h-4 bg-green-500 rounded-full opacity-60"></div>
                  )}
                </div>
              );
            })}
          </div>
        ))}
      </div>
      
      <button
        onClick={() => {
          setBoard(initBoard());
          setSelected(null);
          setValidMoves([]);
          setTurn('white');
        }}
        className="mt-6 px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg shadow-lg transition-colors"
      >
        Reset Game
      </button>
    </div>
  );
};

export default ChessGame;
