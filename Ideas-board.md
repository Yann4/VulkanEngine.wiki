# Architecture

    class Graphics
    {
    private:
        std::unordered_map<GraphicsComponent> objects;
    public:
        bool UpdateObject(std::string identifier, updateInfoStruct& structure)
        {
             if(!objects.contains(identifier))
                 return false;
              objects[identifier].update();
        }

        void Draw(Camera& cam)
        {
             //Hmm.
        }
    };

    struct Buffers
    {
        VertexBuffer vb;
        IndexBuffer ib;
    };
    class GraphicsComponent
    {
    private:
        Buffers* buffers;
        Matrix worldMatrix;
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
             graphics->UpdateObject(graphicsComponent, /*relevant information, matrices and stuff*/);
        }
    }

Have a KD tree of GameObjects which store a hash of the graphics component, and have the Graphics class store all of the actual render stuff in a std::unordered_map, to be referenced by an id of the objects. This will deal with instancing and whatnot.