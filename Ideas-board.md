# Architecture
    class GraphicsComponent
    {
    private:
        VertexBuffer vb;
        IndexBuffer ib;
        //.... 
    private:       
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

Have a KD tree of GameObjects which store a hash of the graphics component, and have the Graphics class store all of the actual render stuff in a std::unordered_map, to be referenced by an id of the objects. This will deal with instancing and whatnot.