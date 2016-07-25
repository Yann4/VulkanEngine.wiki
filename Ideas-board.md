# Architecture

    class Hashable
    {
    protected:
        string doHash() = 0;
    };

    class GraphicsComponent: Hashable
    {
    private:
        string hash = "";
        VertexBuffer vb;
        IndexBuffer ib;
        //.... 
    private:
        string doHash()
        {
             if(hash.empty())
                 hash = std::to_string(std::hash<string>{}(std::to_string(/*all of the data*/)));
        }
    public:
        string getHash()
        {
            if(hash.empty())
                throw std::runtime_error("Hash not performed yet");
            return hash;
        }
    }

    class GameObject
    {
    private:
        string graphicsComponentIdentifier;
        Graphics* graphics;
    public:
        void Draw()
        {
             graphics->DrawObject(graphicsComponent, /*relevant information, matrices and stuff*/);
        }
    }

Have a KD tree of GameObjects which store a hash of the graphics component, and have the Graphics class store all of the actual render stuff in a std::unordered_map, to be referenced by the hash of the objects. This will deal with instancing and whatnot.