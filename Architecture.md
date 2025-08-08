# 3GM Parser - Clean Architecture Design

## Chunk-Based Organization

### Directory Structure
```
src/
├── Core/
│   ├── 3GMParser.cpp          # Main parser controller
│   ├── ChunkReader.cpp        # Generic chunk reading
│   ├── HeaderDetector.cpp     # Header format detection
│   └── FileLoader.cpp         # File I/O operations
├── Chunks/
│   ├── Dot2Chunk.cpp          # Dot2 vertex data processing
│   ├── FDotChunk.cpp          # FDot compressed vertices  
│   ├── LineChunk.cpp          # Line primitives (4-phase processing)
│   ├── PrimChunk.cpp          # Simple primitives
│   ├── TxNmChunk.cpp          # Texture name chunks
│   ├── soPFChunk.cpp          # Animation position keyframes
│   ├── FPosChunk.cpp          # Position data companion
│   └── EndChunk.cpp           # End marker processing
├── Processing/
│   ├── VertexProcessor.cpp    # All 3 vertex algorithms
│   ├── PrimitiveProcessor.cpp # 7 primitive types + flags  
│   ├── SurfaceGenerator.cpp   # Hash system + collision handling
│   └── AnimationProcessor.cpp # soPF + FPos animation system
├── DataStructures/
│   ├── ShapeData.cpp          # Main 3D shape container
│   ├── ChunkHeader.cpp        # Chunk header definitions
│   ├── VertexData.cpp         # Vertex coordinate structures
│   ├── PrimitiveData.cpp      # Primitive/polygon definitions
│   └── SurfaceData.cpp        # Surface batch rendering data
└── Utils/
    ├── ByteSwap.cpp           # Validated byte-swapping
    ├── ErrorHandler.cpp       # ProcessEvent/PostEvent system
    └── MemoryLayout.cpp       # Exact structure sizes
```

### Class Hierarchy

#### Base Classes
```cpp
class ChunkProcessor {
public:
    virtual bool ProcessChunk(const ChunkHeader& header, const uint8_t* data) = 0;
    virtual ChunkType GetChunkType() const = 0;
    virtual ~ChunkProcessor() = default;
};

class 3GMParser {
private:
    std::map<uint32_t, std::unique_ptr<ChunkProcessor>> chunkProcessors;
    
public:
    bool ParseFile(const std::string& filename);
    void RegisterChunkProcessor(uint32_t chunkId, std::unique_ptr<ChunkProcessor> processor);
    ShapeData GetParsedShape() const;
};
```

#### Chunk-Specific Classes
```cpp
class Dot2ChunkProcessor : public ChunkProcessor {
public:
    bool ProcessChunk(const ChunkHeader& header, const uint8_t* data) override;
    ChunkType GetChunkType() const override { return ChunkType::Dot2; }
private:
    void ProcessVertexData(const uint8_t* data, size_t vertexCount);
};

class LineChunkProcessor : public ChunkProcessor {
public:
    bool ProcessChunk(const ChunkHeader& header, const uint8_t* data) override;
    ChunkType GetChunkType() const override { return ChunkType::Line; }
private:
    void Phase1_CountSpecialChunks(const uint8_t* data);
    void Phase2_AllocateMemory(size_t requiredSize);
    void Phase3_ConvertChunkedDataToSurfaces(const uint8_t* inputData);
    void Phase4_SetProcessingFlags();
};

class soPFChunkProcessor : public ChunkProcessor {
public:
    bool ProcessChunk(const ChunkHeader& header, const uint8_t* data) override;
    ChunkType GetChunkType() const override { return ChunkType::soPF; }
private:
    void ProcessAnimationKeyframes(const uint8_t* data);
    void AllocateKeyframeBuffer(size_t bufferSize);
};
```

### Key Design Principles

1. **Single Responsibility**: Each chunk processor handles exactly one chunk type
2. **Validated Algorithms**: All processors use 100% verified RFC algorithms
3. **Memory Safety**: Exact structure sizes from RFC validation
4. **Error Handling**: ProcessEvent/PostEvent system throughout
5. **Testable**: Each chunk processor can be unit tested independently

### Implementation Order

1. Core infrastructure (Parser, ChunkReader, HeaderDetector)
2. Data structures with exact memory layouts
3. Simple chunks (Dot2, TxNm, End) 
4. Complex chunks (Line with 4-phase processing)
5. Animation system (soPF + FPos)
6. Testing against real 3GM files

### Benefits

- **Maintainable**: Clear separation of concerns
- **Extensible**: Easy to add new chunk types  
- **Debuggable**: Isolate issues to specific chunk processors
- **Validated**: Each component based on RFC verification
- **Clean**: No legacy code or assumptions